# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Single-file HTML calculator (`calculator.html`) with no build system, dependencies, or package manager. Open directly in a browser to run.

## Architecture

All logic is contained in `calculator.html`:

- **State variables**: `current`, `expression`, `operator`, `prevValue`, `shouldReset`
- **Display**: Two-line layout — `#expression` (top, shows formula) and `#result` (bottom, shows current value)
- **Core flow**: `inputNum`/`inputDot` → `inputOp` (chains `compute` if mid-expression) → `calculate` (finalizes via `compute`)
- **`compute()`**: Performs the actual arithmetic using `prevValue`, `operator`, and `current`; does not update display
- **Keyboard support**: Handled via `keydown` listener at the bottom of the script

## 언어 지침

- 모든 결과값과 설명은 반드시 한글로 작성한다.

## Style

- Glassmorphism design: `backdrop-filter: blur`, semi-transparent backgrounds, `rgba` colors
- Button types: `.btn-num`, `.btn-op`, `.btn-eq`, `.btn-fn` — each with distinct color theming
- No external CSS or JS dependencies
