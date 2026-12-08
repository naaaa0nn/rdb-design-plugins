# RDB物理設計 — 図書館の貸出（物理制約の抜粋）

物理設計の検査の正例として、design-rdb-physical の見本（`assets/examples/rdb-physical-design.example.md`）と同じ題材で、物理制約の節だけを全制約について書いたもの。見本が載せる制約の見出しは、ここの見出しと同じである。

## 業務制約は一意制約、条件付きの更新、SERIALIZABLE で守る

### 物理制約: 一冊の本の貸出中か延滞の貸出は一つ

- 対象: `loans`
- 実現方法: `book_number`の部分一意index（`status IN ('lent', 'overdue')`）
- 適用時点: 行の書込み時

SQLSTATE `23505`を「貸出中の本を借りる」へ変換する。やり直さない。

### 物理制約: 一人の貸出中と延滞の貸出は5冊まで

- 対象: `loans`
- 実現方法: `SERIALIZABLE`のトランザクションで件数を読んでから書く
- 適用時点: コミット時

SQLSTATE `40001`ならトランザクションの中で最大3回やり直す。

### 物理制約: 現在の版は最後のイベントの版

- 対象: `loans`、`loan_base_events`
- 実現方法: `loans`の`current_version`を読んだ版で条件付きに更新し、`loan_base_events`の`loan_id, version`の一意制約と同じトランザクションで組み合わせる
- 適用時点: 状態変更時

更新件数0か`23505`なら競合として返す。やり直さない。

### 物理制約: 同じ要求の同じ版の回収は一つ

- 対象: `overdue_notice_claimed_events`
- 実現方法: `request_id, version`の一意制約
- 適用時点: 行の書込み時

SQLSTATE `23505`なら、その回収を積まず、送り手はその要求を送らない。やり直さない。

値の範囲のCHECKは、ドメインモデルだけが書く業務の表（`loans`、基底イベント、詳細イベント）には置かない。値が正しいかを決めるのはドメインモデルで、決める場所を二つにしないためである。一方、技術処理の表はドメインモデルの外にある送り手が書く。そこで、`overdue_notice_claimed_events.version`が1以上であることと、`overdue_notice_claimed_events.worker_id`が空でないことは、CHECKで拒む。
