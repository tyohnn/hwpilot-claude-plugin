# 수정의 모양

`edit_hwp` 의 `ops` 에 넣는 수정의 사전이다. 모든 수정의 이름과 키가 여기 있다. 글 수정은 모델이 직접 짓는 수정이라 쓸 때까지 다 적었다. 모양 수정은 대개 `read_guide` 의 자료 묶음에서 옮겨 쓰므로 키만 적고, 쓸 때와 자세한 것은 `ops-look.md` 에 둔다. 묶음의 한도 · 묶음에 함께 싣는 값 · 오류 코드의 처리는 SKILL.md 「5. edit_hwp 전송」에 있다.

주소는 `read_hwp` 나 앞선 답이 준 것만 쓰고, 값은 사용자가 준 사실로만 만든다.

## 글 수정

칸 · 문단에 글을 넣고, 문단 · 표의 뼈대를 더하거나 지우는 수정이다.

| 수정 | 모양 | 쓸 때 |
|---|---|---|
| 채우기 | `{"op": "fill", "target", "value", "mode"?: "auto" · "replace" · "append"}` | 칸 · 문단 · 누름틀에 글을 넣는다. 이름표 옆 칸은 `{"label": "기업명"}` 으로도 가리킨다. 개요에 주소가 있으면 주소를 먼저 쓴다(`my-document.md` 「주소」). `value` 의 줄바꿈(\n)은 문단을 나눈다. 이름표나 글이 이미 든 칸은 `mode` 를 주지 않으면 덮어쓰지 않는다. 이름표는 `{"label", "table"?, "nth"?}` 이고 `table` 로 표를, `nth` 로 같은 이름표 중 몇 번째인지 좁힌다. 이름표 옆이나 아래의 빈 칸에 넣고, 따로 칸이 없는 문서면 같은 줄의 이름표 뒤에 이어 쓰며, 이때 `value` 앞에 \n 을 두지 않는다. 주소는 `T3.r2c1` · `T3.r2c1:p0` · `T3` · `P12` · `N1` · `F:이름` · `field:이름`(이름은 누름틀 이름)이다. 칸 안 문단을 가리키는 `.p1` 은 모양 수정에서만 쓴다 |
| □ | `{"op": "check" · "uncheck", "target": "T3.r2c1:x0"}` | |
| 안내 지우기 | `{"op": "delete_guide", "target"}` | 「작성 후 삭제」 같은 안내 |
| 표 나누기 허용 | `{"op": "allow_split", "target": "T3"}` | 넘친 표를 쪽에서 나뉘게 한다 |
| 도장 | `{"op": "place_seal", "target": "T2.r6c0:s0", "image", "size_mm"?}` | 서명 자리에만, 묶음의 맨 마지막에. `image` 는 편집기에 올려 둔 그림 이름이다 |
| 문단 넣기 | `{"op": "insert_paragraph", "after": "P3" · "start" · "end", "text", "style"?}` | 글의 줄바꿈(\n)은 문단을 나눈다. 새 문단은 앞 문단의 글자 · 문단 모양을 물려받지 않고 스타일의 모양(바탕글이면 10pt 바탕체)으로 선다. 넣은 문단마다 "char_format" · "para_format" 을 보낸다 |
| 지우기 | `{"op": "delete", "target": "P3" · "T2" · "N1"}` | 칸 주소면 칸만 비운다 |
| 스타일 | `{"op": "set_style", "target", "style": "개요 1"}` | 개요의 `[개요 1]` 처럼 문서에 있는 이름만 쓴다 |
| 목록 | `{"op": "set_list", "target", "kind": "bullet" · "number" · "none"}` | |
| 표 넣기 | `{"op": "insert_table", "after", "rows", "cols", "cells"?: [["구분", "내용"], …], "preset"?: "grid" · "info" · "approval" · "plain", "widths"?: [1, 3], "look"?, "space_before_pt"?, "space_after_pt"?}` | 칸 글은 줄마다 배열로 준다. 칸 글의 줄바꿈(\n)도 칸 안 문단을 나눈다. `widths` 는 열마다의 비율이다. `look` 은 `ops-look.md` 「표의 모양」이다. "space_after_pt" 로 표 아래 틈을 바꾼다(주지 않으면 6). "space_before_pt" 는 표 위 틈이다(주지 않으면 0). 막대 제목 바로 뒤의 표에 8 을 준다. "after" 는 문단 넣기처럼 "end"(문서 맨 끝)도 받는다. "start" 로 맨 앞에 표를 넣는 문서는 P0 를 먼저 "fill" 하고 모양까지 입힌 뒤 표를 넣는다. `widths` 는 본문 너비에 맞춰 늘이고 줄인다. `preset` 은 `grid`(바탕을 칠한 굵은 머리 행, 목록 · 비교용) · `info`(바탕을 칠한 이름표 열, 요청자 · 날짜 같은 항목과 값용) · `approval`(오른쪽의 작은 결재 칸과 키 큰 서명 행) · `plain`(기본, 선만)이다 |
| 행 · 열 | `{"op": "insert_row" · "delete_row" · "insert_column" · "delete_column", "target": "T2.r3c1", "where"?: "before" · "after"}` | 답에 `renumbered` 가 오면 그 표의 칸 주소를 개요로 다시 본다. `where` 는 그 칸의 어느 쪽에 넣을지다 |
| 칸 합치기 | `{"op": "merge_cells", "target": "T2.r0c0", "to": "r0c2"}` | `to` 는 「T2.r0c2」 처럼 표 이름을 붙여도 된다 |
| 각주 | `{"op": "insert_footnote", "target": "P3", "text", "after_text"?}` | 근거 법령 · 출처를 단다. "after_text" 는 각주 표시를 바로 뒤에 붙일 글이다 |
| 쪽 나누기 | `{"op": "page_break", "after": "P3" · "end"}` | "target" · "where" 는 받지 않는다. 맨 위 표(T2) 뒤에도 쓴다. 문서 끝(마지막 문단 뒤)에서 나누면 새 쪽에 빈 문단이 하나 생기고 그 주소를 `address` 로 돌려준다. 그 문단도 앞 문단의 모양을 물려받지 않으므로 "fill" 로 글을 넣고 모양을 입힌 뒤 거기서 이어 넣는다. 채우지 않으면 빈 쪽이 남는다 |

## 모양 수정

글자 · 문단 · 표 · 쪽의 생김새를 바꾸는 수정이다. 늘 `read_guide` 자료의 묶음을 옮겨 쓰고 주소와 글만 바꾼다(SKILL.md 「4. 자료 읽기」). 자료 밖의 값을 바꿔야 하거나 이 수정에서 `BAD_*` 오류가 나면 `ops-look.md` 를 읽는다.

| 수정 | 모양 |
|---|---|
| 그림 | `{"op": "insert_image", "target", "svg" 또는 "image", "fit"?: "contain" · "width", "width_mm"?}` |
| 글자 모양 | `{"op": "char_format", "target", "text"?, "bold"?, "italic"?, "underline"?, "strike"?, "size_pt"?, "color"?, "font"?: "gothic" · "myeongjo", "spacing_pct"?, "box"?: {"fill"?, "border"?}, "underline_color"?, "underline_shape"?}` |
| 문단 모양 | `{"op": "para_format", "target", "align"?, "indent_mm"?, "line_spacing"? 또는 "line_height_pt"?, "space_before_pt"?, "space_after_pt"?, "margin_left_mm"?, "margin_right_mm"?, "border"?: {"top"?, "bottom"?, "left"?, "right"?}, "fill"?, "border_pad_mm"?, "tabs"?: [{"pos_mm", "align"?: "right" · "center", "leader"?: "none" · "line" · "dashed" · "dotted"}], "break"?: "word" · "char", "keep_with_next"?, "keep_lines"?}` |
| 테마 | `{"op": "set_theme", "roles": {"band": "#1E3A8A", …}}` |
| 칸 모양 | `{"op": "cell_format", "target": "T2.r1c0", "to"?: "r3c2", "cell": 칸 모양}` |
| 머리말 · 꼬리말 | `{"op": "set_header" · "set_footer", "text" 또는 "lines", "pages"?: "all" · "odd" · "even"}` |
| 쪽 테두리 | `{"op": "page_border", "top"?, "bottom"?, "left"?, "right"?, "gap_mm"?}` |
| 쪽 감추기 | `{"op": "hide_running", "target": "P0", "parts"?: ["header" · "footer" · "page_num" · "border"]}` |
| 도형 | `{"op": "insert_shape", "target": "P0", "x_mm", "y_mm", "w_mm", "h_mm", "fill"}` |
| 쪽 번호 다시 | `{"op": "restart_page_number", "target": "P12", "start": 1}` |
| 용지 | `{"op": "page_setup", "paper"?: "A4" · "B5" · "Letter", "orientation"?: "portrait" · "landscape", "margins_mm"?}` |

### 값의 범위

범위를 벗어난 값은 그 수정을 통째로 거절한다(`BAD_FORMAT` · `BAD_LOOK` · `BAD_LINE`).

| 값 | 범위 |
|---|---|
| "size_pt" | 4~96. 띄움 줄도 4 아래로 내리지 못한다 |
| "spacing_pct" | -50~50 |
| "indent_mm" | -50~50. 음수는 내어쓰기다. 첫 줄은 "margin_left_mm" 에 서고 둘째 줄부터 "margin_left_mm" + \|"indent_mm"\| 에 선다. 「붙임  1. …」 의 둘째 줄을 「1.」 에 맞추려면 "margin_left_mm" 0, "indent_mm" 을 「붙임  」 의 너비만큼 음수로 준다(11pt 에서 약 -12) |
| "line_spacing" · "line_height_pt" | 50~400(%) · 1~100. 둘은 함께 주지 못한다 |
| "space_before_pt" · "space_after_pt" | 0~100 |
| "margin_left_mm" · "margin_right_mm" | 0~50 |
| "border_pad_mm" · 칸의 "pad_mm" | 0~20 |
| 칸의 "height_mm" | 3~250 |
| 선의 "width_mm" | 0.1~2 |
| 그림의 "width_mm" · 도장의 "size_mm" | 10~400 · 8~40 |
| "start"(쪽 번호) | 1~9999 정수 |
| "x_mm" · "y_mm" · "w_mm" · "h_mm"(도형) | 0~500 |
| "gap_mm"(쪽 테두리) | 0~60 |
| 표의 "rows" · "cols" | 1~100 정수 |
| 표의 "widths" | 열마다 0.1~1000(비율), 100개까지 |
| "tabs" · "zones" · "merges" · 머리말 "lines" | 8개 · 40개 · 100개 · 6줄까지 |
| 탭의 "pos_mm" | 0 보다 크고 본문 너비 이하. 오른쪽 끝 탭은 본문 너비 그대로(세로 150 · 가로 좌우 20mm 면 257) 준다 |

색 값(`color` · `fill` · 선의 `color`)은 `#RRGGBB` 이거나 테마의 역할 이름(`text` · `muted` · `line` · `hair` · `zebra` · `strong` · `band` · `onBand` · `mark` · `soft` · `tint` · `bar` · `barSoft`)이다.
선은 `{"style": "solid" · "dashed" · "dotted" · "none", "width_mm"?: 0.1~2, "color"?}` 이고, 굵기는 한글이 쓰는 굵기 가운데 가장 가까운 것으로 옮긴다. 선은 `border` 의 변 · `outer` · 글자 상자 · `diagonal` 모두 `style` 을 꼭 준다.
"style" 의 다른 이름(「dash」 · 「double」)은 `BAD_LINE` 으로 거절한다. 받아 주면 엔진이 선을 말없이 지우기 때문이다.

### 쪽의 본문 칸

빈 문서는 A4 세로에 여백 좌우 30 · 위 20 · 아래 15mm 로 선다. 머리말 칸과 꼬리말 칸이 15mm 씩 늘 있고, 머리말 · 꼬리말을 비워도 그 높이는
본문으로 돌아오지 않는다. 그래서 본문 높이는 용지 높이에서 위아래 여백과 30mm 를 뺀 값이다.

| 쪽 | 본문 너비 × 높이(mm) |
|---|---|
| A4 세로(기본 여백) | 150 × 232 |
| A4 세로, 위아래 12 | 150 × 243 |
| A4 가로(기본 여백) | 237 × 145 |
| A4 가로, 위아래 12 | 237 × 156 |
