- JavaScriptコードのレビュー・改善提案を生成する
- モデルはgpt-3.5-turboを使用する
- トークンリミットを超えた場合は、ファイルを自動分割してAPIを呼び出す

# 投入したコマンド

```
java -jar brain2doc.jar \
--src /Java/brain2doc-src/realworld-main/apps/api/src/app/controllers \
--resource javascript \
--gen review \
--dest C:/tmp/output
--model gpt-3.5-turbo
--auto-split
```

# コンソール表示

```

```

# 生成されたマークダウン

