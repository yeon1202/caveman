# data/

Training pairs for fine-tuning models on caveman-style compression.

## korean_pairs.jsonl

Korean normal → caveman pairs for `korean-full` / `korean-ultra` mode fine-tuning.

- One JSON object per line: `{"normal": "...", "caveman": "..."}`
- 20 seed pairs. Expand before training.
- Covers: explanations, code review comments, error messages, warnings, recommendations.

Add more pairs that exercise:
- 음슴체 어미 변환 (`~합니다 → ~함`)
- 한자어 치환 (`고치다 → 수정`)
- Filler/pleasantry removal
- Code-block / function-name preservation (never compressed)
- Security warnings (stay in 평어체)
