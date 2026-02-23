# 環境セットアップ

## Dockerの準備

```bash
sudo yum -y install docker
sudo systemctl start docker
sudo systemctl enable docker
sudo usermod -aG docker ec2-user
```

---

## Docker Compose の導入

```bash
sudo mkdir -p /usr/local/lib/docker/cli-plugins
sudo curl -fL https://github.com/docker/compose/releases/download/v2.36.0/docker-compose-linux-x86_64 -o /usr/local/lib/docker/cli-plugins/docker-compose
sudo chmod 755 /usr/local/lib/docker/cli-plugins/docker-compose
```

---

## アプリケーション取得

```bash
sudo yum -y install git
git clone https://github.com/sonodaryunosuke/web34class.git
cd web34class
```

---

## コンテナ起動

```bash
docker compose build --no-cache
docker compose up -d
```

---

## MySQLへ接続

```bash
docker exec -it mysql mysql -u root example_db
```

---

## テーブル作成SQL

```sql
CREATE TABLE access_logs (
  id INT AUTO_INCREMENT PRIMARY KEY,
  user_agent TEXT NOT NULL,
  remote_ip TEXT NOT NULL,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE bbs_entries (
  id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  user_id INT UNSIGNED NOT NULL,
  body TEXT NOT NULL,
  image_filename TEXT,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE user_relationships (
  id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  followee_user_id INT UNSIGNED NOT NULL,
  follower_user_id INT UNSIGNED NOT NULL,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE users (
  id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  name TEXT NOT NULL,
  email TEXT NOT NULL,
  password TEXT NOT NULL,
  icon_filename TEXT,
  introduction TEXT,
  cover_filename TEXT,
  birthday DATE,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);
```
