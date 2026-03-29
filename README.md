Showroom Data Pipeline (ETL)
ライブ配信プラットフォーム「SHOWROOM」のイベントデータを自動収集し、Google Cloud BigQueryへ集約・蓄積するためのデータパイプラインです。

概要
本プロジェクトは、日々更新される配信者のイベントランクや獲得ポイントをAPI経由で取得し、分析可能な形式でデータウェアハウス（BigQuery）へ格納するETLプロセスを提供します。

主な機能と設計のこだわり
運用に即した日付調整ロジック 配信イベントの更新タイミングに合わせ、深夜0:00〜4:00の実行分を自動的に「前日分」として処理するロジックを搭載。運用の実態に即したデータ集計を可能にしています。

データの冪等性（Idempotency）の確保 再実行時のデータ重複を防ぐため、ロード前に当該日の既存データを削除する「Delete-Insert方式」を採用。常にクリーンなデータ状態を維持します。

軽量・高速な処理設計 ブラウザ（Selenium）を介さず、Requestsライブラリを使用してAPIから直接JSONデータを取得。リソース消費を抑え、高速かつ安定した動作を実現しています。

ポータビリティの高い構成 認証情報やプロジェクト固有の定数は環境変数から読み込む設計としており、GitHub ActionsやCloud Functions等のクラウド環境への移行が容易です。

技術スタック
Language: Python 3.10+

Cloud: Google Cloud (BigQuery)

Libraries: pandas, google-cloud-bigquery, requests

Data Format: JSON (API Response), DataFrame

セットアップ
リポジトリをクローンします。

依存関係をインストールします。

Bash
pip install -r requirements.txt
Google Cloudのサービスアカウントキーを環境変数 GOOGLE_APPLICATION_CREDENTIALS に設定します。

main.py を実行します。
