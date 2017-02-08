MyPage.jsx

  ↓

panelGroup.jsx

  ↓

panelSlot.jsx

コンポーネントは上記のような順番で呼び出されている。
MyPageではデータベースとURLから必要なデータをてってきてすべてpanelGroupに渡しています。
panelGroupはパネルスロットにとって必要な情報のみを提供しています

## MyPage
  ・db.groupId         グループの番号が入っている

  ・params.editMode    editModeを持っている

  ・params.buttonType  どんなボタンか

  ・db.type            button typeが入ってる（この記述いらんと思うけど一回だけ使ってるから消せない・・・）

  ・db.buttons         複数ボタンが入った配列

  ・params.buttonId    ボタンのID

## panelGroup
  panelSlotに渡すデータ

  ・props.groupId        グループIDパネルスロットはどのグループに属しているのかを知るため

  ・id                   グループの中でどこに置くかを決めるために必要

  ・props.editMode

  ・props.buttonType     パネルグループもタイプを見て色々判断してる

  ・props.buttonArray[]  一つのボタン要素をもらってる

  ・props.buttonId     　ボタンのID

