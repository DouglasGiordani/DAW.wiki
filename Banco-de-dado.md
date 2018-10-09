Estrutura do Baco de dado:

#  Galeria(
# ID integer primary key,
# Nome varchar(50),
# Categoria varchar(50),
# Data date
# );



# Parte do ADM(
# ID integer primary key,
# Nome varchar(50),
# Email varchar(50),
# Tipo varchar(50),
# Senha varchar(20)
# );



# Parte das Fotos(
# ID integer primary key,
# Imagen	varchar(500),
# Data date,
# Idgaleria int,
# foreign key (Idgaleria) references galeria (id));
