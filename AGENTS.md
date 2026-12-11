# visual-media-viewer の開発ルール

## ビルド成果物の整理

- 開発中は、実行中の作業に必要なビルド・テストの中間生成物と、現在の検証に使っている最新ビルドだけを作業用に保持する。
- ビルドとテストを終えたら、最新の検証済み成果物が `dist/<profile>/` にそろっていることを確認する。配布用は `dist/release/` と、必要に応じて `dist/releases/` の検証済み ZIP を使う。配布物の取り扱いは [リリース手順](docs/releasing.md) に従う。
- 作業終了時は、別のビルドやテストが使用していないことを確認し、`target/` と `target-docker/` 配下の不要になった依存ライブラリのビルド出力、増分コンパイル用ファイル、古い debug・release の中間生成物を整理する。テストの出力は、たとえば `target-docker/image-loading-tests/build/`、`target-docker/thumbnail-tests/build/`、`target-docker/video-tests/build/` のように生成先を特定して削除する。
- `target-docker/` にはテスト入力・補助コードもあるため、削除対象は再生成できる出力に限定する。テスト入力、補助コードと最新の検証済み成果物を保持する。
- `dist/backups/` の実行ファイルと `dist/verification/` のプレビューは、開発中に切り戻しや比較が必要な間だけ保持する。作業終了時に、公開済みの配布物を取得できるか、対象コミットまたはタグとビルド手順から再生成できることを確認し、不要になったコピーを整理する。
