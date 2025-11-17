# Prova_Pr-tica_compra_produto_RafaelCorr-aAlmeida


[17/11/2025 09:26:05] Nathan por ai: -- 2. Criar as tabelas
CREATE TABLE Cliente (
    id_cliente SERIAL PRIMARY KEY,
    nome VARCHAR(100) NOT NULL,
    email VARCHAR(100)
);

CREATE TABLE Atendente (
    id_atendente SERIAL PRIMARY KEY,
    nome VARCHAR(100) NOT NULL
);

CREATE TABLE Produto (
    id_produto SERIAL PRIMARY KEY,
    nome VARCHAR(100) NOT NULL,
    valor NUMERIC(10,2) NOT NULL
);

CREATE TABLE Compra (
    id_compra SERIAL PRIMARY KEY,
    id_cliente INT NOT NULL REFERENCES Cliente(id_cliente),
    id_atendente INT NOT NULL REFERENCES Atendente(id_atendente),
    data_compra DATE NOT NULL,
    valor_total NUMERIC(10,2)
);

CREATE TABLE Item_Compra (
    id_item SERIAL PRIMARY KEY,
    id_compra INT NOT NULL REFERENCES Compra(id_compra),
    id_produto INT NOT NULL REFERENCES Produto(id_produto),
    quantidade INT NOT NULL,
    valor_parcial NUMERIC(10,2)
);
