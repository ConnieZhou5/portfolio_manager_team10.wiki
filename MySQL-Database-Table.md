```
CREATE DATABASE IF NOT EXISTS portfolio_db;
USE portfolio_db;

CREATE TABLE PortfolioItem (
  id BIGINT AUTO_INCREMENT PRIMARY KEY,
  ticker VARCHAR(10) NOT NULL,
  quantity INT NOT NULL,
  buyPrice DECIMAL(10,2) NOT NULL,
  buy_date DATE NOT NULL,
);


```