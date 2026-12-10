# 모양 수정의 자세한 것

`edit_hwp` 의 모양 수정마다 쓸 때와, 표의 모양(`look`) · 머리말 · 꼬리말과 쪽 꾸밈 · 쪽 예산의 셈이다. 키의 목록과 값의 범위 · 색 · 선의 꼴 · 쪽의 본문 칸은 `ops.md` 에 있다. 자료 묶음을 옮기다 주소와 글 말고 다른 값을 바꿔야 할 때나 모양 수정에서 `BAD_*` 오류가 났을 때 읽는다.

| 수정 | 모양 | 쓸 때 |
|---|---|---|
| 그림 | `{"op": "insert_image", "target", "svg" 또는 "image", "fit"?: "contain" · "width", "width_mm"?}` | `diagrams.md` 를 본다. `target` 은 칸이나 본문 문단(P12)이고 문단이면 그 문단 끝에 넣는다. `image` 는 편집기에 올려 둔 그림 이름이다. 직접 그리는 도표(조직도 · 흐름 · 일정 · 차트)는 `svg` 로 보내는데, `<svg` 로 시작하고 `width` · `height` 나 `viewBox` 를 주어야 한다. HWP 는 SVG 를 담지 못하므로 서버가 PNG 로 바꿔 넣는다. "width_mm" 은 본문 문단 주소에서만 먹고 글 너비를 넘지 못하며, 칸에서는 그림이 칸에 맞는다 |
| 글자 모양 | `{"op": "char_format", "target", "text"?, "bold"?, "italic"?, "underline"?, "strike"?, "size_pt"?, "color"?, "font"?: "gothic" · "myeongjo", "spacing_pct"?, "box"?: {"fill"?, "border"?}, "underline_color"?, "underline_shape"?}` | `text` 를 주면 문단 안의 그 글만 바꾼다. 같은 글이 여럿이면 모두 바꾸고, 더 긴 낱말 안의 같은 글도 바꾼다(「수신」 을 주면 「수신자」 의 앞 두 글자도 바뀐다). 그 문단에서 한 번만 나오는 글을 준다. 표 칸 주소에도 쓴다. `box` 는 쪽 번호 배지처럼 글자 뒤에 까는 상자다. `box` 의 `border` 는 선이라 `style` 을 꼭 준다. `font` 의 `gothic` 은 고딕(산세리프), `myeongjo` 는 명조(세리프)다. "spacing_pct" 는 자간(%)이다. "underline_color" 는 밑줄 색이고 "underline_shape" 는 `solid` · `dashed` · `dotted` · `double` · `heavy` · `wave` 다 |
| 문단 모양 | `{"op": "para_format", "target", "align"?, "indent_mm"?, "line_spacing"? 또는 "line_height_pt"?, "space_before_pt"?, "space_after_pt"?, "margin_left_mm"?, "margin_right_mm"?, "border"?: {"top"?, "bottom"?, "left"?, "right"?}, "fill"?, "border_pad_mm"?, "tabs"?: [{"pos_mm", "align"?: "right" · "center", "leader"?: "none" · "line" · "dashed" · "dotted"}], "break"?: "word" · "char", "keep_with_next"?, "keep_lines"?}` | 표 칸 주소에도 쓴다. 칸 주소에 주면 그 칸의 문단 모두에 입고, 칸 안 문단 하나만 바꿀 때는 `T1.r0c0.p1` 처럼 문단 주소를 쓴다. `border` 에 주지 않은 변은 선이 없다. 선과 바탕을 걷을 때는 변 하나를 `{"style": "none"}` 으로 준다(빈 `{}` 는 거절한다). "border_pad_mm" 은 하나면 네 변 같게, 넷이면 [왼, 오, 위, 아래]다. "keep_with_next" · "keep_lines" 는 한글에서 연 파일의 쪽 나눔에만 먹고 쪽 그림과 점검은 따르지 않는다. 왼쪽 · 오른쪽 선과 `fill` 은 그 문단의 위 · 아래 간격까지 덮으므로, 막대 제목은 "line_spacing" 을 100 으로, "space_before_pt" · "space_after_pt" 를 0 으로 두고, 위는 앞 문단이나 앞 표의 "space_after_pt" 로, 아래는 다음 문단이나 바로 뒤 표의 "space_before_pt" 를 8 로 주어 띄운다. 탭은 글의 `\t` 가 닿는 자리이고 문단의 왼쪽 여백에서 재며 8개까지 둔다. `leader` 를 `dotted` 로 주면 목차의 점선이 된다. `align` 은 `left` · `center` · `right` · `justify` · `distribute` 이고, `distribute` 는 글자를 너비 끝까지 벌린다(이름표 칸의 「성      명」 처럼). `break` 는 한글 줄바꿈으로 `word` 는 낱말을 쪼개지 않고 `char` 는 글자 단위로 나눈다. "keep_with_next" 는 제목에 쓴다 |
| 테마 | `{"op": "set_theme", "roles": {"band": "#1E3A8A", …}}` | 색 값에 역할 이름을 쓰게 한다. 주지 않은 역할은 흑백 기본값이다. 보낸 묶음 안에서만 쓰이고 파일에는 남지 않는다. 다음 묶음에서 역할 이름을 쓰려면 그 묶음 앞에 다시 보낸다. `roles` 의 값은 `#RRGGBB` 이고 역할 이름은 `ops.md` 의 「색 값」의 목록이다 |
| 칸 모양 | `{"op": "cell_format", "target": "T2.r1c0", "to"?: "r3c2", "cell": 칸 모양}` | 칸 하나나 네모의 칸들을 수정한다. 합친 칸에 걸치면 그 칸까지 넓혀 입힌다 |
| 머리말 · 꼬리말 | `{"op": "set_header" · "set_footer", "text" 또는 "lines", "pages"?: "all" · "odd" · "even"}` | `{page}` · `{pages}` 는 쪽 번호다. 빈 글이면 지운다. `lines` 는 아래 「머리말 · 꼬리말과 쪽 꾸밈」이다 |
| 쪽 테두리 | `{"op": "page_border", "top"?, "bottom"?, "left"?, "right"?, "gap_mm"?}` | 모든 쪽에 선을 긋는다. 준 변만 긋고 `style` 이 `none` 인 변은 긋지 않는다. "gap_mm" 은 숫자 하나거나 `{"top", "bottom", "left", "right"}` 다 |
| 쪽 감추기 | `{"op": "hide_running", "target": "P0", "parts"?: ["header" · "footer" · "page_num" · "border"]}` | 그 문단이 선 쪽에서만 감춘다. 표지에 쓴다 |
| 도형 | `{"op": "insert_shape", "target": "P0", "x_mm", "y_mm", "w_mm", "h_mm", "fill"}` | 그 문단의 쪽에 칠한 네모를 글 뒤로 깐다. 표지의 띠 · 면에 쓴다. "x_mm" · "y_mm" 는 종이 왼쪽 위에서, "w_mm" · "h_mm" 는 네모의 너비 · 높이다 |
| 쪽 번호 다시 | `{"op": "restart_page_number", "target": "P12", "start": 1}` | `target` 이 선 쪽부터 `start` 번호로 다시 센다. 뒤의 쪽은 거기서 이어 세고 꼬리말의 `{page}` 도 그 번호를 보인다. 표지 뒤 본문을 1쪽부터 시작할 때 쓴다 |
| 용지 | `{"op": "page_setup", "paper"?: "A4" · "B5" · "Letter", "orientation"?: "portrait" · "landscape", "margins_mm"?}` | 가로 쪽의 본문 너비는 용지의 긴 변에서 좌우 여백을 뺀 값이다(A4 기본 여백이면 237mm, 좌우 20mm 면 257mm). 표 "widths" 와 탭 "pos_mm" 도 그 너비로 잰다. 높이는 `ops.md` 「쪽의 본문 칸」 |

### 쪽 예산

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
