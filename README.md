# SQL---CREATE-TABLE-
CREATE TABLE produto (
  id_produto        INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  nome              VARCHAR(100)  NOT NULL UNIQUE,
  categoria         VARCHAR(30)   NOT NULL,
  preco             DECIMAL(10,2) NOT NULL,
  preco_promocional DECIMAL(10,2) NULL,
  estoque           INT UNSIGNED  NOT NULL DEFAULT 0,
  ativo             BOOLEAN       NOT NULL DEFAULT TRUE,
  cadastrado_em     DATETIME      NOT NULL
);

INSERT INTO produto (nome, categoria, preco, preco_promocional,
                     estoque, ativo, cadastrado_em) VALUES
('Caderno 96 folhas','papelaria',   18.90, NULL,  40,TRUE, '2026-01-15 09:30:00'),
('Caneta azul',      'escrita',      2.50, 1.99, 200,TRUE, '2026-01-15 09:31:00'),
('Lápis HB',         'escrita',      1.20, NULL, 350,TRUE, '2026-02-03 14:10:00'),
('Borracha',         'escrita',      1.80, NULL,   0,TRUE, '2026-02-03 14:12:00'),
('Mochila',          'bolsas',     129.90,99.90,  15,TRUE, '2026-03-10 10:00:00'),
('Estojo',           'bolsas',      25.00, NULL,  30,TRUE, '2026-03-31 18:45:00'),
('Régua 30 cm',      'escrita',      3.40, NULL,  60,TRUE, '2026-04-02 08:00:00'),
('Cola branca',      'papelaria',    4.75, NULL,   0,FALSE,'2026-04-20 11:20:00'),
('Tesoura',          'papelaria',    9.90, 7.90,  45,TRUE, '2026-05-05 16:00:00'),
('Agenda 2027',      'papelaria',   39.90, NULL,  25,TRUE, '2026-09-01 09:00:00'),
('Calculadora',      'eletrônicos', 45.00, NULL,   8,TRUE, '2026-09-15 13:30:00'),
('Fone de ouvido',   'eletrônicos', 59.90,49.90,   0,FALSE,'2026-10-01 10:15:00');


-- RETORNA TODOS OS DADOS DE UMA TABELA
SELECT * FROM produto;
-- RETORNA COLUNAS ESPECÍFICAS DE UMA TABELA
SELECT nome, preco FROM produto;
-- RETORNA NOME E PRECO * ESTOQUE
SELECT nome, preco * estoque AS valor_em_estoque FROM produto;
-- RETORNA NOME E PREÇO, MAS A COLUNA PRECO FICARÁ COMO PREÇO R$
SELECT nome, preco AS 'Preço R$' FROM produto;

SELECT nome, preco * estoque AS valor
FROM produto
WHERE preco * estoque > 100
ORDER BY valor DESC;

SELECT categoria FROM produto;
SELECT DISTINCT categoria FROM produto;

SELECT DISTINCT categoria, ativo FROM produto;

SELECT COUNT(DISTINCT categoria) AS categoria FROM produto;
SELECT nome FROM produto WHERE estoque = 0;
SELECT nome FROM produto WHERE estoque = 0 AND ativo = TRUE;
SELECT nome FROM produto WHERE estoque = 0 AND ativo = FALSE;

SELECT nome, categoria FROM produto 
WHERE categoria IN('escrita', 'bolsas');

SELECT nome, preco FROM produto 
WHERE preco BETWEEN 5 AND 50 ORDER BY preco;

SELECT nome FROM produto WHERE nome LIKE '%o';
SELECT nome FROM produto WHERE nome LIKE '_a%';
SELECT nome FROM produto WHERE nome LIKE '___e%';
SELECT nome FROM produto WHERE nome LIKE '%a%';
SELECT nome FROM produto WHERE nome NOT LIKE '%a%';


SELECT nome, cadastrado_em FROM produto
WHERE cadastrado_em >= '2026-03-01' 
AND cadastrado_em < '2026-04-01';

SELECT nome FROM produto
WHERE YEAR(cadastrado_em) = 2026 AND MONTH(cadastrado_em) = 1;

