# CustomCrafterAPI Command
CustomCrafter ではゲーム内やコンソールから簡単に情報の取得・設定をすることができるコマンドを提供しています

# Get Commands
## Permission
`cc.command` 権限が必要。  
デフォルトでは OP 権限持ちユーザーのみ利用可能。  
## Description
CustomCrafterAPI の設定を取得し表示します。  
`cc get <プロパティ名>` の書式を利用します。  
プロパティ名は以下に示すとおりです。  
- api-version
- is-stable
- is-beta
- authors
- result-give-cancel
- base-block
- base-block-side
- use-multiple-result-candidates-feature
- registered-recipe-names

# Set Commands
## Permission
`cc.command` 権限が必要。  
デフォルトでは OP 権限持ちユーザーのみ利用可能。  
## Description
CustomCrafterAPI の設定を行います。  
指定した値が正しくない場合は設定されず警告が表示されます。  

`cc set <プロパティ名> <値>` の書式を利用します。  
プロパティ名と値は以下のとおりです。  
- result-give-cancel: `true` もしくは `false`
- base-block: Minecraft のいずれかのブロック
- use-multiple-result-candidate-feature: `true` もしくは `false`
- base-block-side: 3 以上の奇数

# CraftUI Command

## Permission

`cc.craftui.command.open` 権限が必要。  
デフォルトでは許可ユーザーなし。  
LuckPerms など権限設定プラグインを利用して設定する必要がある。  

## Description

`cc open <UI 種別>` の書式を利用します。  
設定可能な UI 種別は以下の通りです。  
- craft: クラフト画面