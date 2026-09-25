-- ============================================================
-- BANCO DE DADOS: Operação Fênix (FPS)
-- Aula 04 — SQL Avançado e Leaderboard
-- Instrutora: ERIKA D G R SANTOS
-- Disciplina: BANCO DE DADOS PARA JOGOS DIGITAIS
-- ============================================================
-- Este script cria o banco, as tabelas e popula com dados
-- fictícios para prática de consultas avançadas (JOIN, GROUP BY,
-- funções de agregação, subconsultas e leaderboards).
-- ============================================================

DROP DATABASE IF EXISTS OperacaoFenix;
CREATE DATABASE OperacaoFenix
    CHARACTER SET utf8mb4
    COLLATE utf8mb4_unicode_ci;

USE OperacaoFenix;

-- ============================================================
-- 1. TABELAS
-- ============================================================

CREATE TABLE Jogador (
    id INT PRIMARY KEY AUTO_INCREMENT,
    nome VARCHAR(50) NOT NULL,
    email VARCHAR(150) UNIQUE NOT NULL,
    pais VARCHAR(50) DEFAULT 'Brasil',
    data_registro DATETIME DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE Partida (
    id INT PRIMARY KEY AUTO_INCREMENT,
    jogador_id INT NOT NULL,
    mapa VARCHAR(50) NOT NULL,
    modo VARCHAR(30) NOT NULL,
    kills INT DEFAULT 0,
    deaths INT DEFAULT 0,
    assists INT DEFAULT 0,
    pontuacao INT DEFAULT 0,
    vitoria BOOLEAN DEFAULT FALSE,
    duracao_segundos INT DEFAULT 0,
    data_partida DATETIME DEFAULT CURRENT_TIMESTAMP,
    temporada INT DEFAULT 2026,
    FOREIGN KEY (jogador_id) REFERENCES Jogador(id) ON DELETE CASCADE
);

-- ============================================================
-- 2. JOGADORES (20 jogadores fictícios)
-- ============================================================

INSERT INTO Jogador (nome, email, pais) VALUES
('ErikaStorm',    'erika.storm@fenix.gg',    'Brasil'),
('AnaSniper',     'ana.sniper@fenix.gg',     'Brasil'),
('LucasBlade',    'lucas.blade@fenix.gg',    'Brasil'),
('PedroFogo',     'pedro.fogo@fenix.gg',     'Brasil'),
('MarinaGhost',   'marina.ghost@fenix.gg',   'Portugal'),
('RafaelWolf',    'rafael.wolf@fenix.gg',    'Brasil'),
('JuliaPhoenix',  'julia.phoenix@fenix.gg',  'Brasil'),
('CarlosVenom',   'carlos.venom@fenix.gg',   'Argentina'),
('BeatrizIce',    'beatriz.ice@fenix.gg',    'Brasil'),
('ThiagoStorm',   'thiago.storm@fenix.gg',   'Brasil'),
('LarissaFury',   'larissa.fury@fenix.gg',   'Brasil'),
('GustavoReaper', 'gustavo.reaper@fenix.gg', 'Brasil'),
('CamilaNova',    'camila.nova@fenix.gg',    'Chile'),
('BrunoTitan',    'bruno.titan@fenix.gg',    'Brasil'),
('FernandaLunar', 'fernanda.lunar@fenix.gg', 'Brasil'),
('DiegoBlaze',    'diego.blaze@fenix.gg',    'México'),
('PatriciaVortex','patricia.vortex@fenix.gg','Brasil'),
('RodrigoFalcon', 'rodrigo.falcon@fenix.gg', 'Brasil'),
('AlineSpectre',  'aline.spectre@fenix.gg',  'Brasil'),
('VitorKraken',   'vitor.kraken@fenix.gg',   'Brasil');

-- ============================================================
-- 3. PARTIDAS (500 registros)
-- ============================================================
-- Estratégia: cada jogador recebe entre 15 e 35 partidas,
-- com kills/deaths/assists/pontuação variando realisticamente.
-- 500 partidas = ~25 por jogador (média).
-- ============================================================

-- Jogador 1 — ErikaStorm (35 partidas, alto desempenho)
INSERT INTO Partida (jogador_id, mapa, modo, kills, deaths, assists, pontuacao, vitoria, duracao_segundos, temporada) VALUES
(1, 'Vale das Sombras', 'Confronto', 22, 5, 8, 2850, TRUE,  1800, 2026),
(1, 'Torre Antiga',     'Domínio',   18, 7, 6, 2400, TRUE,  2100, 2026),
(1, 'Caverna Gelada',   'Sobrevivência', 25, 4, 10, 3100, TRUE, 2400, 2026),
(1, 'Vale das Sombras', 'Confronto', 15, 9, 5, 2100, FALSE, 1700, 2026),
(1, 'Base Militar',     'Confronto', 20, 6, 7, 2650, TRUE,  1900, 2026),
(1, 'Torre Antiga',     'Domínio',   17, 8, 9, 2300, TRUE,  2200, 2026),
(1, 'Caverna Gelada',   'Sobrevivência', 28, 3, 12, 3400, TRUE, 2500, 2026),
(1, 'Vale das Sombras', 'Confronto', 19, 7, 6, 2500, TRUE,  1800, 2026),
(1, 'Base Militar',     'Confronto', 14, 10, 4, 1900, FALSE, 1600, 2026),
(1, 'Torre Antiga',     'Domínio',   21, 5, 8, 2750, TRUE,  2100, 2026),
(1, 'Caverna Gelada',   'Sobrevivência', 24, 6, 9, 3000, TRUE, 2400, 2026),
(1, 'Vale das Sombras', 'Confronto', 16, 8, 5, 2200, FALSE, 1700, 2026),
(1, 'Base Militar',     'Confronto', 23, 4, 10, 2900, TRUE,  1900, 2026),
(1, 'Torre Antiga',     'Domínio',   19, 7, 7, 2450, TRUE,  2200, 2026),
(1, 'Caverna Gelada',   'Sobrevivência', 26, 5, 11, 3200, TRUE, 2500, 2026),
(1, 'Vale das Sombras', 'Confronto', 18, 6, 6, 2400, TRUE,  1800, 2025),
(1, 'Base Militar',     'Confronto', 20, 7, 8, 2600, TRUE,  1900, 2025),
(1, 'Torre Antiga',     'Domínio',   17, 9, 5, 2250, FALSE, 2100, 2025),
(1, 'Caverna Gelada',   'Sobrevivência', 22, 6, 9, 2800, TRUE, 2400, 2025),
(1, 'Vale das Sombras', 'Confronto', 19, 5, 7, 2550, TRUE,  1800, 2025),
(1, 'Base Militar',     'Confronto', 21, 4, 9, 2700, TRUE,  1900, 2025),
(1, 'Torre Antiga',     'Domínio',   16, 8, 6, 2150, FALSE, 2100, 2025),
(1, 'Caverna Gelada',   'Sobrevivência', 25, 5, 10, 3050, TRUE, 2400, 2025),
(1, 'Vale das Sombras', 'Confronto', 20, 6, 8, 2600, TRUE,  1800, 2025),
(1, 'Base Militar',     'Confronto', 18, 7, 6, 2400, TRUE,  1900, 2025),
(1, 'Torre Antiga',     'Domínio',   22, 5, 9, 2800, TRUE,  2100, 2025),
(1, 'Caverna Gelada',   'Sobrevivência', 27, 4, 11, 3300, TRUE, 2400, 2025),
(1, 'Vale das Sombras', 'Confronto', 17, 8, 5, 2250, FALSE, 1800, 2025),
(1, 'Base Militar',     'Confronto', 21, 6, 8, 2700, TRUE,  1900, 2025),
(1, 'Torre Antiga',     'Domínio',   19, 7, 7, 2500, TRUE,  2100, 2025),
(1, 'Caverna Gelada',   'Sobrevivência', 24, 5, 9, 2950, TRUE, 2400, 2025),
(1, 'Vale das Sombras', 'Confronto', 20, 4, 8, 2650, TRUE,  1800, 2025),
(1, 'Base Militar',     'Confronto', 18, 6, 7, 2450, TRUE,  1900, 2025),
(1, 'Torre Antiga',     'Domínio',   23, 5, 10, 2900, TRUE,  2100, 2025),
(1, 'Caverna Gelada',   'Sobrevivência', 26, 4, 11, 3150, TRUE, 2400, 2025);

-- Jogador 2 — AnaSniper (30 partidas, desempenho médio-alto)
INSERT INTO Partida (jogador_id, mapa, modo, kills, deaths, assists, pontuacao, vitoria, duracao_segundos, temporada) VALUES
(2, 'Vale das Sombras', 'Confronto', 18, 6, 5, 2300, TRUE,  1800, 2026),
(2, 'Torre Antiga',     'Domínio',   15, 8, 7, 2000, FALSE, 2100, 2026),
(2, 'Caverna Gelada',   'Sobrevivência', 20, 5, 8, 2600, TRUE, 2400, 2026),
(2, 'Base Militar',     'Confronto', 17, 7, 6, 2200, TRUE,  1900, 2026),
(2, 'Vale das Sombras', 'Confronto', 14, 9, 4, 1900, FALSE, 1800, 2026),
(2, 'Torre Antiga',     'Domínio',   19, 6, 7, 2450, TRUE,  2100, 2026),
(2, 'Caverna Gelada',   'Sobrevivência', 22, 4, 9, 2800, TRUE, 2400, 2026),
(2, 'Base Militar',     'Confronto', 16, 8, 5, 2100, FALSE, 1900, 2026),
(2, 'Vale das Sombras', 'Confronto', 18, 7, 6, 2350, TRUE,  1800, 2026),
(2, 'Torre Antiga',     'Domínio',   20, 5, 8, 2600, TRUE,  2100, 2026),
(2, 'Caverna Gelada',   'Sobrevivência', 21, 6, 8, 2700, TRUE, 2400, 2026),
(2, 'Base Militar',     'Confronto', 15, 9, 4, 1950, FALSE, 1900, 2026),
(2, 'Vale das Sombras', 'Confronto', 17, 6, 6, 2250, TRUE,  1800, 2026),
(2, 'Torre Antiga',     'Domínio',   19, 7, 7, 2450, TRUE,  2100, 2026),
(2, 'Caverna Gelada',   'Sobrevivência', 23, 5, 9, 2900, TRUE, 2400, 2026),
(2, 'Vale das Sombras', 'Confronto', 16, 8, 5, 2100, FALSE, 1800, 2025),
(2, 'Base Militar',     'Confronto', 18, 6, 6, 2350, TRUE,  1900, 2025),
(2, 'Torre Antiga',     'Domínio',   20, 5, 8, 2600, TRUE,  2100, 2025),
(2, 'Caverna Gelada',   'Sobrevivência', 22, 7, 7, 2750, TRUE, 2400, 2025),
(2, 'Vale das Sombras', 'Confronto', 15, 9, 4, 1950, FALSE, 1800, 2025),
(2, 'Base Militar',     'Confronto', 17, 6, 6, 2250, TRUE,  1900, 2025),
(2, 'Torre Antiga',     'Domínio',   19, 7, 7, 2450, TRUE,  2100, 2025),
(2, 'Caverna Gelada',   'Sobrevivência', 21, 5, 8, 2650, TRUE, 2400, 2025),
(2, 'Vale das Sombras', 'Confronto', 18, 6, 6, 2350, TRUE,  1800, 2025),
(2, 'Base Militar',     'Confronto', 16, 8, 5, 2100, FALSE, 1900, 2025),
(2, 'Torre Antiga',     'Domínio',   20, 5, 8, 2600, TRUE,  2100, 2025),
(2, 'Caverna Gelada',   'Sobrevivência', 22, 6, 8, 2750, TRUE, 2400, 2025),
(2, 'Vale das Sombras', 'Confronto', 17, 7, 6, 2250, TRUE,  1800, 2025),
(2, 'Base Militar',     'Confronto', 19, 5, 7, 2450, TRUE,  1900, 2025),
(2, 'Torre Antiga',     'Domínio',   21, 6, 8, 2650, TRUE,  2100, 2025);

-- Jogador 3 — LucasBlade (28 partidas, desempenho médio)
INSERT INTO Partida (jogador_id, mapa, modo, kills, deaths, assists, pontuacao, vitoria, duracao_segundos, temporada) VALUES
(3, 'Vale das Sombras', 'Confronto', 14, 8, 4, 1800, FALSE, 1800, 2026),
(3, 'Torre Antiga',     'Domínio',   16, 7, 6, 2000, TRUE,  2100, 2026),
(3, 'Caverna Gelada',   'Sobrevivência', 18, 6, 7, 2300, TRUE, 2400, 2026),
(3, 'Base Militar',     'Confronto', 13, 9, 4, 1700, FALSE, 1900, 2026),
(3, 'Vale das Sombras', 'Confronto', 15, 7, 5, 1950, TRUE,  1800, 2026),
(3, 'Torre Antiga',     'Domínio',   17, 6, 6, 2150, TRUE,  2100, 2026),
(3, 'Caverna Gelada',   'Sobrevivência', 19, 5, 7, 2400, TRUE, 2400, 2026),
(3, 'Base Militar',     'Confronto', 14, 8, 5, 1850, FALSE, 1900, 2026),
(3, 'Vale das Sombras', 'Confronto', 16, 7, 6, 2050, TRUE,  1800, 2026),
(3, 'Torre Antiga',     'Domínio',   18, 6, 7, 2250, TRUE,  2100, 2026),
(3, 'Caverna Gelada',   'Sobrevivência', 20, 5, 8, 2500, TRUE, 2400, 2026),
(3, 'Base Militar',     'Confronto', 15, 9, 5, 1950, FALSE, 1900, 2026),
(3, 'Vale das Sombras', 'Confronto', 17, 6, 6, 2150, TRUE,  1800, 2026),
(3, 'Torre Antiga',     'Domínio',   19, 7, 7, 2350, TRUE,  2100, 2026),
(3, 'Caverna Gelada',   'Sobrevivência', 21, 5, 8, 2600, TRUE, 2400, 2026),
(3, 'Vale das Sombras', 'Confronto', 15, 8, 5, 1950, FALSE, 1800, 2025),
(3, 'Base Militar',     'Confronto', 17, 6, 6, 2150, TRUE,  1900, 2025),
(3, 'Torre Antiga',     'Domínio',   19, 5, 7, 2350, TRUE,  2100, 2025),
(3, 'Caverna Gelada',   'Sobrevivência', 21, 6, 8, 2550, TRUE, 2400, 2025),
(3, 'Vale das Sombras', 'Confronto', 14, 9, 4, 1800, FALSE, 1800, 2025),
(3, 'Base Militar',     'Confronto', 16, 7, 6, 2050, TRUE,  1900, 2025),
(3, 'Torre Antiga',     'Domínio',   18, 6, 7, 2250, TRUE,  2100, 2025),
(3, 'Caverna Gelada',   'Sobrevivência', 20, 5, 8, 2500, TRUE, 2400, 2025),
(3, 'Vale das Sombras', 'Confronto', 16, 8, 5, 2050, TRUE,  1800, 2025),
(3, 'Base Militar',     'Confronto', 18, 6, 6, 2250, TRUE,  1900, 2025),
(3, 'Torre Antiga',     'Domínio',   20, 5, 8, 2500, TRUE,  2100, 2025),
(3, 'Caverna Gelada',   'Sobrevivência', 22, 6, 9, 2700, TRUE, 2400, 2025),
(3, 'Vale das Sombras', 'Confronto', 17, 7, 6, 2200, TRUE,  1800, 2025);

-- Jogadores 4 a 20 — geração automática com procedimento
-- (para garantir 500+ partidas sem escrever tudo à mão)

DELIMITER //

CREATE PROCEDURE PopularPartidas()
BEGIN
    DECLARE v_jogador INT DEFAULT 4;
    DECLARE v_partidas INT;
    DECLARE i INT;

    WHILE v_jogador <= 20 DO
        -- Cada jogador terá entre 15 e 35 partidas
        SET v_partidas = 15 + FLOOR(RAND() * 21);
        SET i = 0;

        WHILE i < v_partidas DO
            INSERT INTO Partida (
                jogador_id, mapa, modo, kills, deaths, assists,
                pontuacao, vitoria, duracao_segundos, temporada
            ) VALUES (
                v_jogador,
                ELT(FLOOR(1 + RAND() * 5),
                    'Vale das Sombras',
                    'Torre Antiga',
                    'Caverna Gelada',
                    'Base Militar',
                    'Ruínas Perdidas'),
                ELT(FLOOR(1 + RAND() * 3),
                    'Confronto',
                    'Domínio',
                    'Sobrevivência'),
                FLOOR(5 + RAND() * 25),   -- kills: 5 a 30
                FLOOR(2 + RAND() * 15),   -- deaths: 2 a 17
                FLOOR(0 + RAND() * 12),   -- assists: 0 a 12
                FLOOR(800 + RAND() * 2500), -- pontuacao: 800 a 3300
                IF(RAND() > 0.5, TRUE, FALSE),
                FLOOR(1200 + RAND() * 1800), -- duracao: 1200 a 3000
                IF(RAND() > 0.4, 2026, 2025)
            );
            SET i = i + 1;
        END WHILE;

        SET v_jogador = v_jogador + 1;
    END WHILE;
END//

DELIMITER ;

CALL PopularPartidas();

DROP PROCEDURE PopularPartidas;

-- ============================================================
-- 4. VERIFICAÇÃO
-- ============================================================

SELECT 'Total de jogadores:' AS info, COUNT(*) AS total FROM Jogador;
SELECT 'Total de partidas:'  AS info, COUNT(*) AS total FROM Partida;
SELECT 'Partidas por temporada:' AS info, temporada, COUNT(*) AS total
FROM Partida GROUP BY temporada;

-- ============================================================
-- FIM DO SCRIPT
-- ============================================================