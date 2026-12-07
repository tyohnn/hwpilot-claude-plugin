# 수정의 모양

`edit_hwp` 의 `ops` 에 넣는 수정이다. 한 묶음에 100개까지이고 넘으면 하나도 넣지 않으니 큰 일은 절 · 표 하나씩 여러 묶음으로 나눠 차례로 보낸다. 글은 합쳐서 4만 자까지다. 수정 하나는 2만 자 · 500문단까지다.

서버가 수정을 순서대로 적용하고 새 버전을 저장한 뒤 문서를 다시 열어 잰 값(경고 코드 · 주소 · 글자 수 · 쪽 수)으로 답한다. 주소는 `read_hwp` 나 앞선 답이 준 것만 쓰고, 값은 사용자가 준 사실로만 만든다. 묶음에는 `ops` 외에 아래 값이 있다.

- `document` 는 `open_hwp` 나 다른 열기 도구가 돌려준 문서 번호다.
- "return_images" 는 답에 붙일 쪽 그림이다. `none` · `warned`(경고가 난 쪽만, 받은 서식을 작성할 때의 기본) · `changed`(수정한 쪽 모두)이고, 빈 문서에서는 기본이 마지막 두 쪽도 보여 주므로 그 쪽에서 모양을 확인한다.
- "request_summary" 는 이 단계에서 사용자가 바라는 것을 한두 문장(200자까지)으로 적는 선택 값이다. `purpose` 는 문서의 쓰임을 몇 마디(60자까지)로 적는 선택 값이다. 둘 다 사람 · 학교 · 기관 이름, 전화 · 신분 번호, 금액, 주소를 넣지 않는다. "request_summary" 는 계정과 떼어 90일 보관하고 어떤 일에 쓰는지 살피는 데 쓴다.
- `booted` 는 이 대화에서 `boot_hwpilot` 을 이미 불렀을 때만 `true` 로 준다. 부르지 않았으면 넣지 않는다.

## 받은 서식에 내용을 쓰는 수정

| 수정 | 모양 | 쓸 때 |
|---|---|---|
| 채우기 | `{"op": "fill", "target", "value", "mode"?: "auto" · "replace" · "append"}` | 칸 · 문단 · 누름틀에 글을 넣는다. 이름표 옆 칸은 `{"label": "기업명"}` 으로도 가리킨다. 개요에 주소가 있으면 주소를 먼저 쓴다(`edit-forms.md` 「주소」). `value` 의 줄바꿈(\n)은 문단을 나눈다. 이름표나 글이 이미 든 칸은 `mode` 를 주지 않으면 덮어쓰지 않는다. 이름표는 `{"label", "table"?, "nth"?}` 이고 `table` 로 표를, `nth` 로 같은 이름표 중 몇 번째인지 좁힌다. 이름표 옆이나 아래의 빈 칸에 넣고, 따로 칸이 없는 서식이면 같은 줄의 이름표 뒤에 이어 쓰며, 이때 `value` 앞에 \n 을 두지 않는다. 주소는 `T3.r2c1` · `T3.r2c1:p0` · `T3` · `P12` · `N1` · `F:이름` · `field:이름`(이름은 누름틀 이름)이다. 칸 안 문단을 가리키는 `.p1` 은 모양 수정에서만 쓴다 |
| □ | `{"op": "check" · "uncheck", "target": "T3.r2c1:x0"}` | |
| 안내 지우기 | `{"op": "delete_guide", "target"}` | 「작성 후 삭제」 같은 안내 |
| 표 나누기 허용 | `{"op": "allow_split", "target": "T3"}` | 넘친 표를 쪽에서 나뉘게 한다 |
| 그림 | `{"op": "insert_image", "target", "svg" 또는 "image", "fit"?: "contain" · "width", "width_mm"?}` | `diagrams.md` 를 본다. `target` 은 칸이나 본문 문단(P12)이고 문단이면 그 문단 끝에 넣는다. `image` 는 편집기에 올려 둔 그림 이름이다. 직접 그리는 도표(조직도 · 흐름 · 일정 · 차트)는 `svg` 로 보내는데, `<svg` 로 시작하고 `width` · `height` 나 `viewBox` 를 주어야 한다. HWP 는 SVG 를 담지 못하므로 서버가 PNG 로 바꿔 넣는다. "width_mm" 은 본문 문단 주소에서만 먹고 글 너비를 넘지 못하며, 칸에서는 그림이 칸에 맞는다 |
| 도장 | `{"op": "place_seal", "target": "T2.r6c0:s0", "image", "size_mm"?}` | 서명 자리에만, 묶음의 맨 마지막에. `image` 는 편집기에 올려 둔 그림 이름이다 |

## 문서를 작성하는 수정

| 수정 | 모양 | 쓸 때 |
|---|---|---|
| 문단 넣기 | `{"op": "insert_paragraph", "after": "P3" · "start" · "end", "text", "style"?}` | 글의 줄바꿈(\n)은 문단을 나눈다. 새 문단은 앞 문단의 글자 · 문단 모양을 물려받지 않고 스타일의 모양(바탕글이면 10pt 바탕체)으로 선다. 넣은 문단마다 "char_format" · "para_format" 을 보낸다 |
| 지우기 | `{"op": "delete", "target": "P3" · "T2" · "N1"}` | 칸 주소면 칸만 비운다 |
| 스타일 | `{"op": "set_style", "target", "style": "개요 1"}` | 개요의 `[개요 1]` 처럼 문서에 있는 이름만 쓴다 |
| 목록 | `{"op": "set_list", "target", "kind": "bullet" · "number" · "none"}` | |
| 글자 모양 | `{"op": "char_format", "target", "text"?, "bold"?, "italic"?, "underline"?, "strike"?, "size_pt"?, "color"?, "font"?: "gothic" · "myeongjo", "spacing_pct"?, "box"?: {"fill"?, "border"?}, "underline_color"?, "underline_shape"?}` | `text` 를 주면 문단 안의 그 글만 바꾼다. 같은 글이 여럿이면 모두 바꾸고, 더 긴 낱말 안의 같은 글도 바꾼다(「수신」 을 주면 「수신자」 의 앞 두 글자도 바뀐다). 그 문단에서 한 번만 나오는 글을 준다. 표 칸 주소에도 쓴다. `box` 는 쪽 번호 배지처럼 글자 뒤에 까는 상자다. `box` 의 `border` 는 선이라 `style` 을 꼭 준다. `font` 의 `gothic` 은 고딕(산세리프), `myeongjo` 는 명조(세리프)다. "spacing_pct" 는 자간(%)이다. "underline_color" 는 밑줄 색이고 "underline_shape" 는 `solid` · `dashed` · `dotted` · `double` · `heavy` · `wave` 다 |
| 문단 모양 | `{"op": "para_format", "target", "align"?, "indent_mm"?, "line_spacing"? 또는 "line_height_pt"?, "space_before_pt"?, "space_after_pt"?, "margin_left_mm"?, "margin_right_mm"?, "border"?: {"top"?, "bottom"?, "left"?, "right"?}, "fill"?, "border_pad_mm"?, "tabs"?: [{"pos_mm", "align"?: "right" · "center", "leader"?: "none" · "line" · "dashed" · "dotted"}], "break"?: "word" · "char", "keep_with_next"?, "keep_lines"?}` | 표 칸 주소에도 쓴다. 칸 주소에 주면 그 칸의 문단 모두에 입고, 칸 안 문단 하나만 바꿀 때는 `T1.r0c0.p1` 처럼 문단 주소를 쓴다. `border` 에 주지 않은 변은 선이 없다. 선과 바탕을 걷을 때는 변 하나를 `{"style": "none"}` 으로 준다(빈 `{}` 는 거절한다). "border_pad_mm" 은 하나면 네 변 같게, 넷이면 [왼, 오, 위, 아래]다. "keep_with_next" · "keep_lines" 는 한글에서 연 파일의 쪽 나눔에만 먹고 쪽 그림과 점검은 따르지 않는다. 왼쪽 · 오른쪽 선과 `fill` 은 그 문단의 위 · 아래 간격까지 덮으므로, 막대 제목은 "line_spacing" 을 100 으로, "space_before_pt" · "space_after_pt" 를 0 으로 두고, 위는 앞 문단이나 앞 표의 "space_after_pt" 로, 아래는 다음 문단이나 바로 뒤 표의 "space_before_pt" 를 8 로 주어 띄운다. 탭은 글의 `\t` 가 닿는 자리이고 문단의 왼쪽 여백에서 재며 8개까지 둔다. `leader` 를 `dotted` 로 주면 목차의 점선이 된다. `align` 은 `left` · `center` · `right` · `justify` · `distribute` 이고, `distribute` 는 글자를 너비 끝까지 벌린다(이름표 칸의 「성      명」 처럼). `break` 는 한글 줄바꿈으로 `word` 는 낱말을 쪼개지 않고 `char` 는 글자 단위로 나눈다. "keep_with_next" 는 제목에 쓴다 |
| 테마 | `{"op": "set_theme", "roles": {"band": "#1E3A8A", …}}` | 색 값에 역할 이름을 쓰게 한다. 주지 않은 역할은 흑백 기본값이다. 보낸 묶음 안에서만 쓰이고 파일에는 남지 않는다. 다음 묶음에서 역할 이름을 쓰려면 그 묶음 앞에 다시 보낸다. `roles` 의 값은 `#RRGGBB` 이고 역할 이름은 아래 「색 값」의 목록이다 |
| 표 넣기 | `{"op": "insert_table", "after", "rows", "cols", "cells"?: [["구분", "내용"], …], "preset"?: "grid" · "info" · "approval" · "plain", "widths"?: [1, 3], "look"?, "space_before_pt"?, "space_after_pt"?}` | 칸 글은 줄마다 배열로 준다. 칸 글의 줄바꿈(\n)도 칸 안 문단을 나눈다. `widths` 는 열마다의 비율이다. `look` 은 아래 「표의 모양」이다. "space_after_pt" 로 표 아래 틈을 바꾼다(주지 않으면 6). "space_before_pt" 는 표 위 틈이다(주지 않으면 0). 막대 제목 바로 뒤의 표에 8 을 준다. "after" 는 문단 넣기처럼 "end"(문서 맨 끝)도 받는다. "start" 로 맨 앞에 표를 넣는 문서는 P0 를 먼저 "fill" 하고 모양까지 입힌 뒤 표를 넣는다. `widths` 는 본문 너비에 맞춰 늘이고 줄인다. `preset` 은 `grid`(바탕을 칠한 굵은 머리 행, 목록 · 비교용) · `info`(바탕을 칠한 이름표 열, 요청자 · 날짜 같은 항목과 값용) · `approval`(오른쪽의 작은 결재 칸과 키 큰 서명 행) · `plain`(기본, 선만)이다 |
| 행 · 열 | `{"op": "insert_row" · "delete_row" · "insert_column" · "delete_column", "target": "T2.r3c1", "where"?: "before" · "after"}` | 답에 `renumbered` 가 오면 그 표의 칸 주소를 개요로 다시 본다. `where` 는 그 칸의 어느 쪽에 넣을지다 |
| 칸 합치기 | `{"op": "merge_cells", "target": "T2.r0c0", "to": "r0c2"}` | `to` 는 「T2.r0c2」 처럼 표 이름을 붙여도 된다 |
| 칸 모양 | `{"op": "cell_format", "target": "T2.r1c0", "to"?: "r3c2", "cell": 칸 모양}` | 칸 하나나 네모의 칸들을 수정한다. 합친 칸에 걸치면 그 칸까지 넓혀 입힌다 |
| 각주 | `{"op": "insert_footnote", "target": "P3", "text", "after_text"?}` | 근거 법령 · 출처를 단다. "after_text" 는 각주 표시를 바로 뒤에 붙일 글이다 |
| 머리말 · 꼬리말 | `{"op": "set_header" · "set_footer", "text" 또는 "lines", "pages"?: "all" · "odd" · "even"}` | `{page}` · `{pages}` 는 쪽 번호다. 빈 글이면 지운다. `lines` 는 아래 「머리말 · 꼬리말과 쪽 꾸밈」이다 |
| 쪽 테두리 | `{"op": "page_border", "top"?, "bottom"?, "left"?, "right"?, "gap_mm"?}` | 모든 쪽에 선을 긋는다. 준 변만 긋고 `style` 이 `none` 인 변은 긋지 않는다. "gap_mm" 은 숫자 하나거나 `{"top", "bottom", "left", "right"}` 다 |
| 쪽 감추기 | `{"op": "hide_running", "target": "P0", "parts"?: ["header" · "footer" · "page_num" · "border"]}` | 그 문단이 선 쪽에서만 감춘다. 표지에 쓴다 |
| 도형 | `{"op": "insert_shape", "target": "P0", "x_mm", "y_mm", "w_mm", "h_mm", "fill"}` | 그 문단의 쪽에 칠한 네모를 글 뒤로 깐다. 표지의 띠 · 면에 쓴다. "x_mm" · "y_mm" 는 종이 왼쪽 위에서, "w_mm" · "h_mm" 는 네모의 너비 · 높이다 |
| 쪽 나누기 | `{"op": "page_break", "after": "P3" · "end"}` | "target" · "where" 는 받지 않는다. 맨 위 표(T2) 뒤에도 쓴다. 문서 끝(마지막 문단 뒤)에서 나누면 새 쪽에 빈 문단이 하나 생기고 그 주소를 `address` 로 돌려준다. 그 문단도 앞 문단의 모양을 물려받지 않으므로 "fill" 로 글을 넣고 모양을 입힌 뒤 거기서 이어 넣는다. 채우지 않으면 빈 쪽이 남는다 |
| 쪽 번호 다시 | `{"op": "restart_page_number", "target": "P12", "start": 1}` | `target` 이 선 쪽부터 `start` 번호로 다시 센다. 뒤의 쪽은 거기서 이어 세고 꼬리말의 `{page}` 도 그 번호를 보인다. 표지 뒤 본문을 1쪽부터 시작할 때 쓴다 |
| 용지 | `{"op": "page_setup", "paper"?: "A4" · "B5" · "Letter", "orientation"?: "portrait" · "landscape", "margins_mm"?}` | 가로 쪽의 본문 너비는 용지의 긴 변에서 좌우 여백을 뺀 값이다(A4 기본 여백이면 237mm, 좌우 20mm 면 257mm). 표 "widths" 와 탭 "pos_mm" 도 그 너비로 잰다. 높이는 아래 「쪽의 본문 칸」 |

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
| 표의 "widths" | 열마다 0.1~100, 100개까지 |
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

- "margins_mm" 은 숫자 하나(네 변 모두)거나 `{"top", "bottom", "left", "right"}` 다. 주지 않은 변은 그대로 둔다.
- 가로 쪽에서도 "left" · "right" 는 글이 흐르는 긴 변의 좌우다. 가로 채점기준표의 표 너비는 237mm 로 잡는다.
- 여백을 뺀 가로나 세로가 30mm 보다 좁으면 `BAD_PAGE` 로 거절한다.
- 시험대의 「쪽 채움」(남은 높이)과 경고의 "over_mm" 은 모두 mm 다. 표 행의 "height_mm" 을 더할 때 이 본문 높이를 넘지 않게 맞춘다.
- 첫 묶음을 작성하기 전에 높이를 어림한다. 글 한 줄은 「크기(pt) × 줄 간격(%) ÷ 100 × 0.35」mm 다. 11pt · 160 은 약 6.1mm, 11pt · 150 은 5.7mm,
  10pt · 140 은 4.9mm, 9pt · 130 은 4.1mm 다. 앞뒤 간격과 띄움 줄은 pt × 0.35mm, 표 행은 "height_mm" 그대로(글이 넘치면 행이 자란다)다.
  줄 수는 본문 너비 150mm 에 11pt 한글 약 40자로 센다.

쪽 예산은 아래 셈으로 잡는다. 시험대의 「쪽 채움」과 2 ~ 3mm 안에서 맞는다.

| 무엇 | 셈 |
|---|---|
| 글 한 줄 | 크기(pt) × 0.353 × 줄 간격(%) ÷ 100 mm |
| 글자 너비 | 한글 한 자 = 크기(pt) × 0.353 mm(10pt 3.5mm · 11pt 3.9mm), 숫자 · 영문 그 0.55배, 띄어쓰기 · 쉼표 · 마침표 0.3배 |
| 칸에 드는 너비 | 열 너비 − 칸의 왼쪽 · 오른쪽 "pad_mm" |
| 칸에 드는 줄 수 | 칸 글의 너비 ÷ 칸에 드는 너비를 올린 값 |
| 표 행 높이 | "height_mm" 과 (줄 수 × 한 줄 + 위 · 아래 "pad_mm") 가운데 큰 것 |
| 표 높이 | 행 높이의 합 + 표의 "space_before_pt" · "space_after_pt"(pt × 0.353) |
| 이름표 열의 바닥 | 한 줄에 드는 너비: 글자 너비의 합 + 왼쪽 · 오른쪽 "pad_mm" + 1mm. 10pt · 기본 여백에서 두 글자 약 12mm, 네 글자 약 19mm, 여섯 글자 약 26mm |
| 자주 쓰는 열의 바닥(10pt, 기본 칸 여백) | 「번호」 · 「순번」 머리 11 ~ 12mm, 날짜 「2026. 12. 31.」 28 ~ 29mm, 날짜에 요일 「(목)」 을 붙이면 약 34mm, 금액 「12,345,000」 약 23mm. 영문 대문자는 한 자에 크기의 0.6배로 잡는다 |
| 숫자 · 「%」 열의 바닥(10pt, 기본 칸 여백) | 「100%」 13mm, 「100.0%」 16mm, 단가 「12,500」 15mm, 「1,250,000」 20mm. 「%」 는 한글 한 자만큼 넓다. 기본 칸 여백은 왼쪽 · 오른쪽 1.8mm, 위 · 아래 0.5mm 다 |

- 작성하기 전에 쪽마다 위 셈으로 높이를 더해 본문 높이의 75 ~ 95% 에 맞춘다. 95% 를 넘긴 쪽은 한컴의 글꼴에서 마지막 줄이 다음 쪽으로 밀릴 수 있다.
- 쪽이 넘치면 이 순서로 덜어 낸다. ① "page_setup" 으로 위아래 여백을 12mm 로(세로 A4 에서 11mm 를 번다) ② 본문 줄 간격 160 → 150 ③ 표의 칸 위아래 "pad_mm" 과
  빈 쓰기 칸의 "height_mm" ④ 띄움 줄과 문단 간격. 제목 앞 간격(`HEADING_TIGHT` 의 바닥)과 글자 크기는 마지막이다. 막대 제목 하나는 막대 높이에 앞뒤 숨을 더해 약 15 ~ 18mm 를 먹으므로
  쪽 예산에 처음부터 넣는다.
- "height_mm" 과 위 · 아래 "pad_mm" 을 함께 준 행은 키가 고정되어 글이 늘어도 자라지 않는다. 줄 수 × 한 줄 + 위 · 아래 여백이 "height_mm" 을
  넘지 않게 한다. 넘으면 `CELL_CLIPPED` 의 "over_mm" 만큼 키운다.

### 표의 모양

"insert_table" 에 `look` 을 주면 프리셋 위에 준 값만 덮는다.

```json
{"look": {
  "align": "center",
  "cell": {"border": {"bottom": {"style": "solid", "width_mm": 0.12, "color": "hair"}}},
  "zones": [
    {"rows": [0, 0], "look": {"fill": "band", "char": {"color": "onBand", "bold": true}}},
    {"rows": [-1, -1], "look": {"fill": "zebra"}}
  ],
  "outer": {"style": "solid", "width_mm": 0.4},
  "merges": [[3, 0, 3, 1]]
}}
```

- `cell` 은 모든 칸, `zones` 는 행 · 열 구간(`[첫, 끝]`, 0 부터, -1 은 마지막)이다. 적힌 순서로 겹치고 뒤의 구역이 준 값만 이긴다(뒤 구역이 주지 않은 값은 앞 구역의 것이 남는다).
  `rows` 와 `cols` 를 함께 주면 두 구간이 겹친 칸만이다. 구역마다 `look` 이 꼭 있어야 한다. 칸 하나나 네모 하나의 바탕은 이렇게 칠하거나 "cell_format" 으로 칠한다.
- `merges` 는 `[첫 행, 첫 열, 끝 행, 끝 열]` 이다. 합쳐져 사라질 칸에도 `cells` 의 자리를 비우지 말고 `""` 를 둔다. 두 줄 머리(위 행에 「위험도」, 아래 행에 「빈도 · 강도 · 위험도」)는
  위 행을 가로로 합치고, 아래로 이어지는 머리 칸은 세로로 합친다.
- 칸 모양은 `{"fill"?: 색 또는 "none", "border"?: {"top"?, "bottom"?, "left"?, "right"?}, "valign"?: "top" · "middle" · "bottom", "pad_mm"?: 하나 또는 [왼, 오, 위, 아래], "height_mm"?, "char"?: 글자 모양, "para"?: 문단 모양, "diagonal"?: {"dir"?: "slash" · "backslash" · "both", "style", "width_mm"?, "color"?}, "vertical"?: 참 · 거짓}` 이다. "cell_format" 의 `cell` 도 같다.
- `fill` 에 `"none"` 을 주면 preset 이 칠한 바탕을 걷는다.
- `diagonal` 은 칸을 가로지르는 선이다(시간표 모서리 칸 같은). `slash` 는 /, `backslash` 는 \, `both` 는 둘 다 긋는다. `style` 이 `none` 이 아니면 `dir` 이 필요하고, `none` 이면 선을 지운다.
- `vertical` 은 칸 글을 위에서 아래로 세운다(결재란 옆의 「결재」 같은). 글자가 쌓여 행이 늘어나므로 원하는 높이는 "height_mm" 로 준다. `false` 로 주면 되돌린다.
- `look` 의 `align`(`left` · `center` · `right`)은 표가 본문에서 서는 자리다.
- 맞닿은 두 칸의 변은 한 선이라 한 번만 그려지므로, 변을 주는 수정은 두 칸 모두에 준다. 위 칸의 `bottom` 을 그으면 아래 칸의 `top` 도 그 선이 된다. 거꾸로 뒤에 입힌 구역이 아래 행의 `top` 을 "none" 으로
  주면 위 행의 `bottom` 선도 지워진다. 줄 노트처럼 행마다 점선을 긋는 칸은 `top` · `bottom` 을 같은 점선으로 주고 `outer` 로 바깥만 걷는다.
- `outer` 는 구역을 다 입힌 뒤 표 바깥 변에만 긋는다. 선 하나면 네 변 모두, `{"top"?, "bottom"?, "left"?, "right"?}` 면 준 변만이다.
- 바탕을 칠한 칸끼리 맞닿은 변에 선이 없으면 흰 틈이 보인다. 그 변을 바탕과 같은 색 선으로 준다. `merges` 는 모양을 다 입힌 뒤 합친다.
- 행 높이는 그 행에서 가장 큰 "height_mm" 다. "height_mm" 은 가장 낮은 높이라 글이 넘치면 대개 행이 자라지만, 행마다 "height_mm" 과 위아래 "pad_mm" 을
  함께 준 표에서는 행이 자라지 않고 글이 잘린 적이 있다. 점검의 `CELL_CLIPPED` 가 그 칸을 짚는다. `look` 의 "para" 는 `tabs` 를 받지 않는다. 칸 안의 탭은 표를 넣은 뒤 칸 주소에 "para_format" 으로 준다.
- `merges` 의 한 칸짜리(`[6, 1, 6, 1]`)는 합칠 것이 없어 `BAD_LOOK` 으로 표째 거절한다. 두 칸 이상만 적는다.
- 머리 행을 쪽마다 되풀이하는 수정은 없다. 한 쪽을 넘는 목록은 쪽마다 표를 따로 넣고(사이에 "page_break"), 표마다 머리 행을 둔다. 쪽을 넘겨 흘려야 하면
  "allow_split" 을 주되 둘째 쪽에는 머리가 없다는 것을 알고 쓴다.
- 오른쪽에 붙은 작은 표(결재란 같은)는 "insert_table" 의 `look` 에 `"align": "right"` 를 준다. 표를 만든 뒤에는 자리를 옮기지 못한다.

### 머리말 · 꼬리말과 쪽 꾸밈

"set_header" · "set_footer" 에 `text` 대신 `lines` 를 주면 줄마다 모양을 입힌다. 줄은 6개까지다.

```json
{"op": "set_header", "lines": [
  {"runs": [{"text": "02", "char": {"bold": true, "color": "mark"}}, {"text": " 추진 배경"}, {"text": "\t{page}"}],
   "char": {"size_pt": 8.5, "color": "muted"},
   "para": {"tabs": [{"pos_mm": 150, "align": "right"}]}}
]}
```

- 한 줄은 `{"text"?, "runs"?: [{"text", "char"?}], "char"?: 글자 모양, "para"?: 문단 모양}` 이고 `text` 나 `runs` 가운데 하나를 준다. 줄의 `char` 를 먼저, 조각의 `char` 를 그 위에 입힌다. 줄 글과 조각 글은 각각 200자까지, 조각은 한 줄에 20개까지다.
- 머리말 · 꼬리말 문단의 `border` · `fill` 은 그려지지 않아 받지 않는다. 머리말 밑줄 · 꼬리말 윗줄은 "page_border", 띠는 "insert_shape" 로 낸다.
- 왼쪽 글과 오른쪽 쪽 번호는 오른쪽 탭 하나로 나눈다. 글자 상자(`box`)는 탭 바로 뒤에 두지 않는다. 엔진이 상자를 탭 앞으로 당긴다.
- "page_border" 의 "gap_mm" 은 종이 가장자리에서 선까지다(기본 10). 빈 문서(A4)는 머리말이 위에서 20mm, 본문이 35mm 에서 시작하고 꼬리말은 아래 30mm 안에 선다. 머리말 밑줄은 `{"top": 27}` 쯤이고, 선을 본문 너비에 맞추려면 `left` · `right` 를 30 으로 준다. 꼬리말의 선은 꼬리말 **아래**(`{"bottom": 24}`)에 둔다. 꼬리말 위(아래에서 28~33mm)에 그은 선은 쪽이 꽉 찼을 때 마지막 본문 줄을 긋는다. 꼬리말 위에 선이 꼭 있어야 하면 꼬리말의 첫 줄을 탭 채움선으로 낸다.
- "hide_running" 의 `parts` 를 주지 않으면 그 쪽의 머리말 · 꼬리말 · 쪽 번호 · 쪽 테두리를 모두 감춘다. 빈 목록이면 감추기를 걷는다.
- "insert_shape" 는 종이 왼쪽 위에서 잰 자리에 놓이고 종이를 벗어나지 못한다. 글 뒤에 깔려 본문을 밀지 않으므로, 띠 위에 얹을 글은 그 문단에 "space_before_pt" 와 "color": "onBand" 로 맞춘다. 넣은 도형은 지울 주소가 없어 "undo_hwp" 로 묶음째 되돌린다.

## 오류

- 한 묶음의 수정은 순서대로 들어가고, 주소는 그때마다의 문서를 가리킨다. 문단 · 표를 넣는 수정이 실패하면 그것이 받을 주소(P# · T#)가 생기지 않는다.
  그 주소를 가리키는 뒤 수정은 `NOT_FOUND` 가 되고, 그 뒤에 넣은 문단의 번호는 하나씩 당겨져 다른 문단을 가리킨다. 넣는 수정이 실패하면 묶음의
  나머지를 믿지 말고, 답의 `address` 와 개요를 다시 보고 남은 수정을 다음 묶음으로 보낸다.
- 오류의 `error` 를 보고 수정한다. `NO_STYLE` 이면 `msg` 에 든 스타일 이름 가운데서 고르고, `GONE` 이면 지운 주소이므로 개요를 다시 본다.
- `BAD_COLOR` · `BAD_THEME` · `BAD_LINE` · `BAD_FORMAT` 이면 그 수정은 들어가지 않은 것이다. `msg` 의 범위 · 이름대로 수정해 다시 보낸다.
- `BAD_PRESET` · `BAD_WIDTHS` · `BAD_LOOK` 이면 표가 들어가지 않은 것이다. `msg` 대로 수정해 같은 "insert_table" 을 다시 보낸다.
- `BAD_RUNNING` 이면 머리말 · 꼬리말을 바꾸지 않은 것이다. `BAD_PAGE_BORDER` · `BAD_HIDE` · `BAD_SHAPE` 도 그 수정이 들어가지 않은 것이다. `msg` 의 이름(`lines[1].runs[0]` 처럼)과 범위대로 수정해 다시 보낸다.
- 무료 · 베이직은 문서를 실제로 바꾼 `edit_hwp` 한 번이 이번 달 수정 한 회다. 실패하거나 아무것도 바뀌지 않은 묶음은 세지 않는다. 그러니 한 요청의 수정은 되도록 한 묶음에 모아 보낸다. 답의 "edits" 가 남은 횟수와 다시 채워지는 날이다. "edits_note" 가 있으면 그 한 줄을 사용자에게 그대로 전한다.
- `EDITS_SPENT` 이면 이번 달 수정을 다 쓴 것이다. 문서는 바뀌지 않았다. 다시 보내지 말고 `show_edit_limit` 을 한 번 불러 안내 카드를 띄운 뒤, 답이 알려 준 날짜를 한 줄로 전한다. 값이나 이용권은 말하지 않는다.
- `EXCEPTION` 이면 사용자에게 「이 부분은 넣지 못했어요」처럼 전한다. 같은 수정을 되풀이하지 않고 `edit_hwp` 의 다른 수정으로 돌아간다.
