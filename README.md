create table aluno(
matricula int primary key,
nome varchar(100) not null,
telefone varchar(20)
);

create table instrutores(
id_instrutor int primary key,
nome varchar(100) not null,
especialidade varchar(100) not null
);

create table treinos(
id_treino int primary key,
nome_treino varchar(100) not null,
nivel_dificuldade varchar(10) not null,
id_instrutor int,


foreign key (id_instrutor)
references instrutores(id_instrutor)
);

create table aluno_treino(
matricula int,
id_treino int,

primary key(matricula, id_treino),

foreign key(matricula)
references aluno(matricula),

foreign key(id_treino)
references treinos(id_treino)


);
