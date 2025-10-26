#!/usr/bin/env python3  
"""  
novel_generator.py  
  
Generate a full-length novel from an outline with a hard ban on ellipses.  
  
Usage:  
  python novel_generator.py outline.md --words 80000 --seed 7 --title "Working Title"  
  python novel_generator.py outline.json --words 90000  
  
Outline formats supported:  
- Markdown:  
  # Book Title  
  ## Chapter 1: The Arrival  
  - Beat: Protagonist reaches the city  
  - Beat: First impression of the harbor  
  ## Chapter 2: Old Debts  
  - Beat: A creditor appears  
  ...  
  
- JSON:  
  {  
    "title": "Book Title",  
    "chapters": [  
      {"title": "The Arrival", "beats": ["Protagonist reaches the city", "First impression of the harbor"]},  
      {"title": "Old Debts", "beats": ["A creditor appears"]}  
    ]  
  }  
"""  
  
from __future__ import annotations  
import argparse, json, math, os, random, re, sys, textwrap  
from dataclasses import dataclass, field  
from typing import List, Optional, Dict, Any  
  
# ---------- Hard rules ----------  
ELLIPSIS_PATTERNS = [r"\.\.\.", r"…"]  
ELLIPSIS_RE = re.compile("|".join(f"(?:{p})" for p in ELLIPSIS_PATTERNS))  
  
def assert_no_ellipses(txt: str, where: str = "text") -> None:  
    """Strict validator: crash if any ellipses slipped in."""  
    m = ELLIPSIS_RE.search(txt)  
    if m:  
        # Show a short excerpt with the violation  
        start = max(0, m.start() - 20)  
        end = min(len(txt), m.end() + 20)  
        snippet = txt[start:end].replace("\n", " ")  
        raise ValueError(f"Ellipses are forbidden in {where}. Found near: {snippet!r}")  
  
def sanitize_ellipses(txt: str) -> str:  
    """Proactively replace ellipses with safer punctuation before validation."""  
    # Strategy: replace with an em dash when inside a sentence, or a period otherwise.  
    # This keeps rhythm without trailing dots.  
    txt = re.sub(r"\.\.\.", "—", txt)  
    txt = re.sub(r"…", "—", txt)  
    return txt  
  
# ---------- Data model ----------  
@dataclass  
class Scene:  
    title: str  
    beats: List[str] = field(default_factory=list)  
  
@dataclass  
class Chapter:  
    title: str  
    scenes: List[Scene] = field(default_factory=list)  
  
@dataclass  
class Book:  
    title: str  
    chapters: List[Chapter] = field(default_factory=list)  
  
# ---------- Outline parsing ----------  
MD_H1 = re.compile(r"^\s*#\s+(.*)")  
MD_H2 = re.compile(r"^\s*##\s+(.*)")  
MD_BEAT = re.compile(r"^\s*[-*]\s*(?:Beat:\s*)?(.*)")  
  
def parse_markdown_outline(path: str) -> Book:  
    title = "Untitled"  
    chapters: List[Chapter] = []  
    current_ch: Optional[Chapter] = None  
    current_scene: Optional[Scene] = None  
  
    with open(path, "r", encoding="utf-8") as f:  
        for line in f:  
            line = line.rstrip("\n")  
            if not line.strip():  
                continue  
            if m := MD_H1.match(line):  
                title = m.group(1).strip()  
            elif m := MD_H2.match(line):  
                # Start a new chapter; ensure previous scene is stored  
                if current_ch:  
                    if current_scene:  
                        current_ch.scenes.append(current_scene)  
                        current_scene = None  
                    chapters.append(current_ch)  
                current_ch = Chapter(title=m.group(1).strip(), scenes=[])  
                current_scene = Scene(title="Opening", beats=[])  
            elif m := MD_BEAT.match(line):  
                beat = m.group(1).strip()  
                if current_scene is None:  
                    current_scene = Scene(title="Scene", beats=[])  
                current_scene.beats.append(beat)  
  
    if current_ch:  
        if current_scene:  
            current_ch.scenes.append(current_scene)  
        chapters.append(current_ch)  
  
    # If no scenes, create a single scene per chapter with chapter title as beat  
    for ch in chapters:  
        if not ch.scenes:  
            ch.scenes = [Scene(title="Scene", beats=[ch.title])]  
        # Ensure each chapter has at least one beat  
        for sc in ch.scenes:  
            if not sc.beats:  
                sc.beats = [sc.title]  
  
    return Book(title=title, chapters=chapters)  
  
def parse_json_outline(path: str) -> Book:  
    with open(path, "r", encoding="utf-8") as f:  
        data = json.load(f)  
    title = data.get("title", "Untitled")  
    chapters_json = data.get("chapters", [])  
    chapters: List[Chapter] = []  
    for ch in chapters_json:  
        ch_title = ch.get("title", "Chapter")  
        beats = ch.get("beats") or []  
        scenes_json = ch.get("scenes")  
        scenes: List[Scene] = []  
        if scenes_json:  
            for sc in scenes_json:  
                scenes.append(Scene(title=sc.get("title","Scene"), beats=sc.get("beats") or []))  
        else:  
            scenes.append(Scene(title="Opening", beats=beats or [ch_title]))  
        chapters.append(Chapter(title=ch_title, scenes=scenes))  
    return Book(title=title, chapters=chapters)  
  
def parse_outline(path: str) -> Book:  
    if path.lower().endswith(".json"):  
        return parse_json_outline(path)  
    return parse_markdown_outline(path)  
  
# ---------- Writer interfaces ----------  
class Writer:  
    """Strategy interface for prose generation."""  
    def paragraph(self, prompt: str, target_words: int, seed: int) -> str:  
        raise NotImplementedError  
  
class RuleBasedWriter(Writer):  
    """  
    Lightweight prose expansion that stays coherent at the paragraph level.  
    Not Shakespeare—designed to produce volume while remaining readable.  
    """  
    def __init__(self):  
        self.lex_person = ["the narrator", "the traveler", "the artisan", "the scholar", "the captain", "the wanderer", "the witness"]  
        self.lex_mood = ["quietly", "briefly", "patiently", "with resolve", "with care", "with doubt", "with a steady breath"]  
        self.lex_sense = ["the light", "the dust", "the distant bell", "the harbor wind", "footsteps", "the hush before dawn", "a rustle at the gate"]  
        self.lex_motion = ["walks", "studies", "measures", "listens", "leans", "pauses", "turns", "waits"]  
        self.lex_pivot = ["Meanwhile", "After a while", "In that moment", "By twilight", "At first light", "Before long"]  
        self.lex_reflect = ["This is how it begins", "So the promise turns to deed", "Here is the measure of courage", "Memory keeps its ledger", "The city answers in kind"]  
  
    def paragraph(self, prompt: str, target_words: int, seed: int) -> str:  
        rng = random.Random(seed)  
        sents: List[str] = []  
        # Aim for ~20–30 words per sentence  
        n_sents = max(3, min(8, target_words // rng.randint(14, 24)))  
        for i in range(n_sents):  
            a = rng.choice(self.lex_person)  
            b = rng.choice(self.lex_motion)  
            c = rng.choice(self.lex_mood)  
            d = rng.choice(self.lex_sense)  
            pivot = rng.choice(self.lex_pivot)  
            reflect = rng.choice(self.lex_reflect)  
            # Mix template shapes to avoid monotony  
            if i % 3 == 0:  
                sent = f"{a.capitalize()} {b} {c}, taking note of {d} as {pivot.lower()} the path bends toward purpose."  
            elif i % 3 == 1:  
                sent = f"{pivot}, {a} {b} again and gathers what can be carried from {d}, because {reflect.lower()}."  
            else:  
                sent = f"In the wake of {d}, {a} {b} {c}; {reflect}."  
            # Inject prompt detail lightly  
            if rng.random() < 0.6:  
                sent = sent.replace("purpose", prompt.lower())  
            # Keep sentence tidy  
            sent = sanitize_ellipses(sent)  
            assert_no_ellipses(sent, where="sentence")  
            sents.append(sent)  
        para = " ".join(sents)  
        # Final tidy  
        para = sanitize_ellipses(para)  
        assert_no_ellipses(para, where="paragraph")  
        return para  
  
# Optional: plug in your own LLM here without changing the rest of the pipeline.  
class CustomLLMWriter(Writer):  
    """  
    Skeleton writer that you can implement to call your preferred LLM.  
    Make sure to call `sanitize_ellipses` on model output and then `assert_no_ellipses`.  
    """  
    def __init__(self):  
        pass  
  
    def paragraph(self, prompt: str, target_words: int, seed: int) -> str:  
        # Pseudocode:  
        # response = call_your_model(  
        #   system="You are a careful novelist. Never use ellipses; prefer em dashes or periods.",  
        #   user=f"Write a cohesive paragraph (~{target_words} words) expanding this scene beat: {prompt}. Avoid ellipses completely."  
        # )  
        # txt = response.strip()  
        txt = f"This is a placeholder paragraph expanding: {prompt}. Replace this with your LLM call."  
        txt = sanitize_ellipses(txt)  
        assert_no_ellipses(txt, where="CustomLLMWriter paragraph")  
        return txt  
  
# ---------- Novel assembly ----------  
def distribute_wordcount(total_words: int, n_chapters: int, scenes_per_chapter: List[int], rng: random.Random) -> List[List[int]]:  
    """  
    Allocate words per scene with some variance, summing to total_words.  
    """  
    weights = []  
    for spc in scenes_per_chapter:  
        # Give chapters with more scenes a bit more weight  
        w = [rng.uniform(0.8, 1.2) for _ in range(spc)]  
        weights.append(w)  
  
    total_weight = sum(sum(row) for row in weights)  
    words_per_point = total_words / total_weight  
    allocation = []  
    for row in weights:  
        allocation.append([max(80, int(round(words_per_point * w))) for w in row])  
  
    # Adjust rounding drift  
    diff = total_words - sum(sum(a) for a in allocation)  
    flat = [(ci, si) for ci, row in enumerate(allocation) for si, _ in enumerate(row)]  
    rng.shuffle(flat)  
    i = 0  
    step = 1 if diff > 0 else -1  
    while diff != 0 and i < len(flat):  
        ci, si = flat[i]  
        allocation[ci][si] += step  
        diff -= step  
        i += 1  
    return allocation  
  
def scene_to_paragraphs(writer: Writer, scene: Scene, words_for_scene: int, seed_base: int) -> List[str]:  
    # Decide 3–7 paragraphs per scene depending on words  
    rng = random.Random(seed_base)  
    min_p, max_p = 3, 7  
    n_paras = max(min_p, min(max_p, words_for_scene // rng.randint(120, 220)))  
    if n_paras < 3:  
        n_paras = 3  
    # Allocate words per paragraph  
    base = [rng.uniform(0.8, 1.25) for _ in range(n_paras)]  
    s = sum(base)  
    para_targets = [max(60, int(words_for_scene * b / s)) for b in base]  
  
    # Cycle beats if fewer than paragraphs  
    beats = scene.beats or [scene.title]  
    paras: List[str] = []  
    for i in range(n_paras):  
        beat = beats[i % len(beats)]  
        para = writer.paragraph(beat, para_targets[i], seed_base + i + 1)  
        para = sanitize_ellipses(para)  
        assert_no_ellipses(para, where=f"scene '{scene.title}' paragraph")  
        paras.append(para)  
    return paras  
  
def compile_book(book: Book, target_words: int, writer: Writer, seed: int) -> str:  
    rng = random.Random(seed)  
    scenes_per_chapter = [max(1, len(ch.scenes)) for ch in book.chapters]  
    allocation = distribute_wordcount(target_words, len(book.chapters), scenes_per_chapter, rng)  
  
    lines: List[str] = []  
    # Title page  
    title = book.title.strip() or "Untitled"  
    title = sanitize_ellipses(title)  
    assert_no_ellipses(title, where="title")  
    lines.append(title)  
    lines.append("=" * len(title))  
    lines.append("")  
  
    for ci, ch in enumerate(book.chapters):  
        ch_title = (ch.title or f"Chapter {ci+1}").strip()  
        ch_title = sanitize_ellipses(ch_title)  
        assert_no_ellipses(ch_title, where=f"chapter title {ci+1}")  
        lines.append(f"Chapter {ci+1}: {ch_title}")  
        lines.append("-" * (9 + len(ch_title)))  
        lines.append("")  
  
        for si, scene in enumerate(ch.scenes):  
            # Scene header (optional)  
            if scene.title and scene.title.lower() != "opening":  
                sc_title = sanitize_ellipses(scene.title.strip())  
                assert_no_ellipses(sc_title, where=f"scene title {ci+1}.{si+1}")  
                lines.append(f"{sc_title}")  
                lines.append("")  
            paras = scene_to_paragraphs(writer, scene, allocation[ci][si], seed + ci * 1000 + si * 10)  
            for p in paras:  
                # Wrap to a reasonable width for plain text output  
                wrapped = textwrap.fill(p, width=90, replace_whitespace=False, drop_whitespace=False)  
                wrapped = sanitize_ellipses(wrapped)  
                assert_no_ellipses(wrapped, where="wrapped paragraph")  
                lines.append(wrapped)  
                lines.append("")  
        lines.append("")  
  
    manuscript = "\n".join(lines)  
    manuscript = sanitize_ellipses(manuscript)  
    assert_no_ellipses(manuscript, where="final manuscript")  
    return manuscript  
  
# ---------- CLI ----------  
def main(argv: Optional[List[str]] = None) -> int:  
    ap = argparse.ArgumentParser(description="Generate a novel from an outline with no ellipses.")  
    ap.add_argument("outline", help="Path to outline (.md or .json)")  
    ap.add_argument("--words", type=int, default=80000, help="Target word count (default: 80000)")  
    ap.add_argument("--seed", type=int, default=7, help="Random seed for reproducibility")  
    ap.add_argument("--title", type=str, default=None, help="Override book title")  
    ap.add_argument("--writer", choices=["rule", "custom"], default="rule", help="Writer backend")  
    ap.add_argument("--out", type=str, default="manuscript.txt", help="Output file path")  
    args = ap.parse_args(argv)  
  
    book = parse_outline(args.outline)  
    if args.title:  
        book.title = args.title  
  
    writer: Writer  
    if args.writer == "rule":  
        writer = RuleBasedWriter()  
    else:  
        writer = CustomLLMWriter()  
  
    manuscript = compile_book(book, args.words, writer, args.seed)  
    # Final safety pass  
    manuscript = sanitize_ellipses(manuscript)  
    assert_no_ellipses(manuscript, where="post-compile")  
  
    with open(args.out, "w", encoding="utf-8") as f:  
        f.write(manuscript)  
  
    print(f"Wrote: {args.out} ({len(manuscript.split())} words)")  
    return 0  
  
if __name__ == "__main__":  
    try:  
        raise SystemExit(main())  
    except ValueError as e:  
        # Clear, actionable error if ellipses made it through anywhere  
        sys.stderr.write(f"\nERROR: {e}\n")  
        sys.exit(2)  
