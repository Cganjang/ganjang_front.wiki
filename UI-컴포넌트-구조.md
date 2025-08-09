<html><head></head><body><h1>피그마 컴포넌트 현재 폴더 구조 분배</h1>
<h2>현재 존재하는 컴포넌트 ✅</h2>
<ul>
<li><strong>icon</strong> → <code>base/icon/</code> (이미 존재)</li>
<li><strong>button</strong> → <code>base/button/</code> (이미 존재)</li>
<li><strong>label</strong> → <code>base/label/</code> (이미 존재)</li>
<li><strong>avatar</strong> → <code>base/avatar/</code> (이미 존재)</li>
<li><strong>divider</strong> → <code>base/divider/</code> (이미 존재)</li>
</ul>
<hr>
<h2>추가 필요한 컴포넌트 배치</h2>
<h3>📁 <code>base/</code> 폴더에 추가</h3>
<pre><code>base/
├── badge/          # 새로 추가
├── chips/          # 새로 추가
└── link/           # 새로 추가
</code></pre>
<h3>📁 <code>forms/</code> 폴더에 추가</h3>
<pre><code>forms/
├── checkbox/       # 새로 추가
├── radiobutton/    # 새로 추가  
├── switch/         # 새로 추가
├── textfield/      # 새로 추가
├── textarea/       # 새로 추가
└── select/         # 새로 추가
</code></pre>
<h3>📁 <code>feedback/</code> 폴더에 추가</h3>
<pre><code>feedback/
├── alert/          # 새로 추가
├── toast/          # 새로 추가
├── loading/        # 새로 추가
├── progressbar/    # 새로 추가
└── tooltip/        # 새로 추가
</code></pre>
<h3>📁 <code>data-display/</code> 폴더에 추가</h3>
<pre><code>data-display/
├── table/          # 새로 추가
├── card/           # 새로 추가
└── accordian/      # 새로 추가 (피그마 명칭 그대로)
</code></pre>
<h3>📁 <code>navigation/</code> 폴더에 추가</h3>
<pre><code>navigation/
├── tab/            # 새로 추가
├── breadcrumbs/    # 새로 추가
├── pagination/     # 새로 추가
├── buttonNavigation/ # 새로 추가
├── sideNavigation/ # 새로 추가
└── header/         # 새로 추가
</code></pre>
<h3>📁 <code>layout/</code> 폴더에 추가</h3>
<pre><code>layout/
├── carosual/       # 새로 추가 (피그마 명칭 그대로)
└── responsive/     # 새로 추가
</code></pre>
<h3>📁 <code>overlay/</code> 폴더에 추가</h3>
<pre><code>overlay/
└── modal/          # 새로 추가
</code></pre>
<h3>📁 새 폴더 생성 필요</h3>
<pre><code>utilities/          # 새 카테고리
├── mode/           # 새로 추가
└── localization/   # 새로 추가
</code></pre>
<hr>
<h2>📋 전체 분배 요약</h2>

피그마 컴포넌트 | 배치 위치 | 상태
-- | -- | --
icon | base/icon/ | ✅ 존재
utilities | utilities/ | 🆕 신규 카테고리
mode | utilities/mode/ | 🆕 추가
label | base/label/ | ✅ 존재
button | base/button/ | ✅ 존재
checkbox | forms/checkbox/ | 🆕 추가
radiobutton | forms/radiobutton/ | 🆕 추가
switch | forms/switch/ | 🆕 추가
textfield | forms/textfield/ | 🆕 추가
textarea | forms/textarea/ | 🆕 추가
select | forms/select/ | 🆕 추가
avatar | base/avatar/ | ✅ 존재
accordian | data-display/accordian/ | 🆕 추가
badge | base/badge/ | 🆕 추가
tooltip | feedback/tooltip/ | 🆕 추가
divider | base/divider/ | ✅ 존재
chips | base/chips/ | 🆕 추가
card | data-display/card/ | 🆕 추가
table | data-display/table/ | 🆕 추가
alert | feedback/alert/ | 🆕 추가
toast | feedback/toast/ | 🆕 추가
loading | feedback/loading/ | 🆕 추가
progressbar | feedback/progressbar/ | 🆕 추가
modal | overlay/modal/ | 🆕 추가
link | base/link/ | 🆕 추가
breadcrumbs | navigation/breadcrumbs/ | 🆕 추가
tab | navigation/tab/ | 🆕 추가
buttonNavigation | navigation/buttonNavigation/ | 🆕 추가
pagination | navigation/pagination/ | 🆕 추가
sideNavigation | navigation/sideNavigation/ | 🆕 추가
header | navigation/header/ | 🆕 추가
carosual | layout/carosual/ | 🆕 추가
responsive | layout/responsive/ | 🆕 추가
localization | utilities/localization/ | 🆕 추가