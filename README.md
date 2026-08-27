<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>SONO — O Universo do Sono</title>

<style>

/* =========================
   RESET
========================= */

*{
    margin:0;
    padding:0;
    box-sizing:border-box;
}

html{
    scroll-behavior:smooth;
}

body{
    font-family:Arial, Helvetica, sans-serif;
    background:#050509;
    color:#fff;
    overflow-x:hidden;
}

/* =========================
   FUNDO
========================= */

body::before{
    content:"";
    position:fixed;
    inset:0;
    z-index:-3;

    background:
        radial-gradient(
            circle at 15% 20%,
            rgba(91,65,220,.25),
            transparent 30%
        ),
        radial-gradient(
            circle at 85% 15%,
            rgba(0,140,255,.14),
            transparent 30%
        ),
        radial-gradient(
            circle at 50% 100%,
            rgba(100,40,200,.15),
            transparent 35%
        ),
        #050509;
}

body::after{
    content:"";
    position:fixed;
    inset:0;
    z-index:-2;

    background-image:
        radial-gradient(
            circle,
            rgba(255,255,255,.75) 1px,
            transparent 1px
        );

    background-size:100px 100px;
    opacity:.12;
}

/* =========================
   ESTRELAS
========================= */

.stars{
    position:fixed;
    inset:0;
    z-index:-1;
    pointer-events:none;
}

.star{
    position:absolute;
    color:#9284ff;
    font-size:14px;
    animation:twinkle 2s infinite alternate;
}

.s1{top:15%;left:8%}
.s2{top:25%;left:30%;animation-delay:.5s}
.s3{top:12%;right:14%;animation-delay:1s}
.s4{top:50%;right:8%;animation-delay:1.4s}
.s5{bottom:18%;left:12%;animation-delay:.8s}
.s6{bottom:12%;right:28%;animation-delay:.2s}
.s7{top:70%;left:45%;animation-delay:1.2s}

@keyframes twinkle{
    from{
        opacity:.15;
        transform:scale(.7);
    }
    to{
        opacity:1;
        transform:scale(1.2);
    }
}

/* =========================
   HEADER
========================= */

header{
    position:fixed;
    top:0;
    left:0;
    right:0;
    height:76px;

    display:flex;
    align-items:center;
    justify-content:space-between;

    padding:0 7%;

    background:rgba(5,5,9,.78);
    backdrop-filter:blur(18px);

    border-bottom:1px solid rgba(255,255,255,.07);

    z-index:100;
}

.logo{
    display:flex;
    align-items:center;
    gap:11px;

    font-size:20px;
    font-weight:800;
    letter-spacing:-1px;
}

.logo-icon{
    width:40px;
    height:40px;

    display:flex;
    align-items:center;
    justify-content:center;

    border-radius:13px;

    background:
        linear-gradient(
            135deg,
            #745cff,
            #299fff
        );

    box-shadow:
        0 0 30px rgba(105,80,255,.4);

    font-size:21px;
}

nav{
    display:flex;
    gap:32px;
}

nav button{
    background:none;
    border:0;
    color:#8e91a0;
    cursor:pointer;

    font-size:13px;

    transition:.3s;
}

nav button:hover{
    color:#fff;
}

.header-btn{
    background:
        rgba(255,255,255,.05);

    color:#fff;

    border:1px solid rgba(255,255,255,.1);

    border-radius:30px;

    padding:11px 18px;

    cursor:pointer;

    font-size:12px;

    transition:.3s;
}

.header-btn:hover{
    border-color:#725cff;
    background:rgba(114,92,255,.15);
}

/* =========================
   HERO
========================= */

section{
    scroll-margin-top:90px;
}

.hero{
    min-height:100vh;

    display:grid;
    grid-template-columns:1fr 1fr;

    align-items:center;

    gap:40px;

    padding:130px 8% 70px;
}

.badge{
    display:inline-flex;
    align-items:center;
    gap:9px;

    padding:8px 14px;

    border-radius:30px;

    background:rgba(113,91,255,.1);

    border:1px solid rgba(113,91,255,.3);

    color:#a99cff;

    font-size:10px;
    font-weight:bold;

    letter-spacing:1.5px;
}

.dot{
    width:6px;
    height:6px;

    border-radius:50%;

    background:#8c78ff;

    box-shadow:0 0 12px #8c78ff;
}

.hero h1{
    margin-top:24px;

    font-size:clamp(55px,7vw,90px);

    line-height:.93;

    letter-spacing:-5px;
}

.gradient{
    background:
        linear-gradient(
            90deg,
            #fff,
            #9b8aff,
            #45c5ff
        );

    -webkit-background-clip:text;
    color:transparent;
}

.hero p{
    max-width:580px;

    margin-top:28px;

    color:#9295a5;

    font-size:15px;

    line-height:1.8;
}

.buttons{
    display:flex;
    gap:13px;

    margin-top:34px;
}

.btn{
    border:0;

    padding:14px 21px;

    border-radius:13px;

    font-size:13px;
    font-weight:bold;

    cursor:pointer;

    transition:.3s;
}

.primary{
    color:#fff;

    background:
        linear-gradient(
            135deg,
            #755cff,
            #327dff
        );

    box-shadow:
        0 15px 40px rgba(75,65,255,.25);
}

.primary:hover{
    transform:translateY(-3px);

    box-shadow:
        0 20px 50px rgba(75,65,255,.4);
}

.secondary{
    color:#c7c9d3;

    background:#101117;

    border:1px solid rgba(255,255,255,.08);
}

.secondary:hover{
    background:#191a23;
    color:#fff;
}

/* =========================
   LUA
========================= */

.visual{
    height:520px;

    display:flex;
    align-items:center;
    justify-content:center;

    position:relative;
}

.orbit{
    position:absolute;

    width:500px;
    height:190px;

    border:1px solid rgba(125,105,255,.25);

    border-radius:50%;

    transform:rotate(-25deg);
}

.moon{
    position:relative;

    width:310px;
    height:310px;

    border-radius:50%;

    background:
        radial-gradient(
            circle at 32% 28%,
            #f5f6ff,
            #a5a9df 32%,
            #555b91 63%,
            #191c3b
        );

    box-shadow:
        0 0 50px rgba(140,140,255,.45),
        0 0 120px rgba(90,70,255,.2),
        inset -35px -30px 60px rgba(0,0,0,.5);

    animation:float 5s ease-in-out infinite;
}

.moon:after{
    content:"";

    position:absolute;
    inset:-13px;

    border-radius:50%;

    border:1px solid rgba(140,125,255,.25);
}

.crater{
    position:absolute;

    border-radius:50%;

    background:rgba(40,44,85,.3);

    box-shadow:
        inset 5px 5px 12px rgba(0,0,0,.2);
}

.c1{
    width:55px;
    height:55px;
    top:60px;
    left:60px;
}

.c2{
    width:32px;
    height:32px;
    top:125px;
    left:185px;
}

.c3{
    width:65px;
    height:65px;
    top:185px;
    left:140px;
}

.c4{
    width:25px;
    height:25px;
    top:220px;
    left:70px;
}

@keyframes float{
    0%,100%{
        transform:translateY(0);
    }

    50%{
        transform:translateY(-15px);
    }
}

/* =========================
   SEÇÕES
========================= */

.content-section{
    padding:110px 8%;
}

.label{
    color:#8977ff;

    font-size:10px;
    font-weight:bold;

    letter-spacing:2px;

    margin-bottom:15px;
}

.title{
    max-width:720px;

    font-size:clamp(34px,4vw,53px);

    line-height:1.05;

    letter-spacing:-2px;
}

.subtitle{
    max-width:650px;

    margin-top:17px;

    color:#858998;

    font-size:14px;

    line-height:1.8;
}

/* =========================
   CARDS
========================= */

.cards{
    display:grid;

    grid-template-columns:
        repeat(3,1fr);

    gap:18px;

    margin-top:50px;
}

.card{
    padding:30px;

    min-height:240px;

    border-radius:22px;

    background:
        linear-gradient(
            145deg,
            rgba(255,255,255,.06),
            rgba(255,255,255,.015)
        );

    border:1px solid rgba(255,255,255,.08);

    transition:.35s;
}

.card:hover{
    transform:translateY(-7px);

    border-color:
        rgba(120,100,255,.45);

    box-shadow:
        0 25px 60px rgba(0,0,0,.35);
}

.icon{
    width:52px;
    height:52px;

    display:flex;
    align-items:center;
    justify-content:center;

    border-radius:15px;

    background:rgba(115,92,255,.12);

    border:1px solid rgba(115,92,255,.15);

    font-size:22px;

    margin-bottom:27px;
}

.card h3{
    font-size:19px;
    margin-bottom:12px;
}

.card p{
    color:#858998;

    font-size:13px;

    line-height:1.75;
}

/* =========================
   STATS
========================= */

.stats{
    display:grid;

    grid-template-columns:
        repeat(4,1fr);

    gap:18px;

    margin-top:18px;
}

.stat{
    padding:25px;

    border-radius:20px;

    background:#090a0f;

    border:1px solid rgba(255,255,255,.07);
}

.number{
    font-size:33px;
    font-weight:800;

    background:
        linear-gradient(
            90deg,
            #fff,
            #8170ff
        );

    -webkit-background-clip:text;
    color:transparent;
}

.stat p{
    margin-top:7px;

    color:#747887;

    font-size:12px;

    line-height:1.5;
}

/* =========================
   INSÔNIA
========================= */

.insomnia{
    display:grid;

    grid-template-columns:
        1fr 1fr;

    gap:70px;

    align-items:center;
}

.list{
    display:grid;
    gap:20px;

    margin-top:30px;
}

.list-item{
    display:flex;
    gap:14px;
}

.check{
    min-width:28px;
    height:28px;

    display:flex;
    align-items:center;
    justify-content:center;

    border-radius:50%;

    background:rgba(115,92,255,.12);

    color:#a095ff;
}

.list-item h4{
    margin-bottom:5px;
    font-size:14px;
}

.list-item p{
    color:#7c808f;
    font-size:12px;
    line-height:1.6;
}

.dark-box{
    padding:38px;

    border-radius:25px;

    background:
        linear-gradient(
            145deg,
            #11121b,
            #08090e
        );

    border:1px solid rgba(255,255,255,.08);

    box-shadow:
        0 30px 70px rgba(0,0,0,.3);
}

.dark-box h3{
    font-size:25px;
    margin-bottom:10px;
}

.dark-box > p{
    color:#777b8b;

    font-size:13px;
    line-height:1.7;

    margin-bottom:28px;
}

.bar-item{
    margin-top:20px;
}

.bar-top{
    display:flex;
    justify-content:space-between;

    color:#999daa;

    font-size:12px;

    margin-bottom:8px;
}

.bar{
    height:7px;

    background:#191a22;

    border-radius:20px;

    overflow:hidden;
}

.bar span{
    display:block;

    height:100%;

    border-radius:20px;

    background:
        linear-gradient(
            90deg,
            #6c55ff,
            #40baff
        );
}

/* =========================
   QUIZ
========================= */

.quiz-section{
    padding:110px 8%;

    max-width:1100px;

    margin:auto;

    text-align:center;
}

.quiz-section .subtitle{
    margin-left:auto;
    margin-right:auto;
}

.quiz{
    margin-top:45px;

    padding:40px;

    text-align:left;

    border-radius:27px;

    background:
        linear-gradient(
            145deg,
            #11111b,
            #08090e
        );

    border:1px solid rgba(255,255,255,.09);

    box-shadow:
        0 30px 80px rgba(0,0,0,.35);
}

/* PROGRESSO */

.progress{
    height:6px;

    background:#1b1c25;

    border-radius:20px;

    overflow:hidden;

    margin-bottom:32px;
}

.progress-bar{
    width:20%;
    height:100%;

    border-radius:20px;

    background:
        linear-gradient(
            90deg,
            #735cff,
            #39baff
        );

    transition:.4s;
}

/* NÚMERO */

.question-number{
    color:#8977ff;

    font-size:10px;
    font-weight:bold;

    letter-spacing:2px;

    margin-bottom:14px;
}

/* PERGUNTA */

.question{
    font-size:24px;

    line-height:1.4;

    margin-bottom:27px;
}

/* OPÇÕES */

.answers{
    display:grid;
    gap:11px;
}

.answer{
    width:100%;

    padding:17px 20px;

    border-radius:13px;

    background:#11121a;

    border:1px solid rgba(255,255,255,.08);

    color:#c4c7d1;

    font-size:14px;

    text-align:left;

    cursor:pointer;

    transition:.25s;
}

.answer:hover{
    color:#fff;

    background:#1a1929;

    border-color:#705cff;

    transform:translateX(5px);
}

.answer.correct{
    color:#5ee6a5;

    background:rgba(50,210,135,.1);

    border-color:#3fd491;
}

.answer.wrong{
    color:#ff7188;

    background:rgba(255,60,90,.1);

    border-color:#ff506c;
}

/* =========================
   RESULTADO
========================= */

.result{
    display:none;

    text-align:center;

    padding:25px;
}

.result-icon{
    font-size:60px;

    margin-bottom:18px;
}

.result h2{
    font-size:30px;
}

.score{
    margin-top:14px;

    color:#a4a7b5;

    font-size:17px;
}

.message{
    margin-top:9px;

    color:#777b8b;

    font-size:13px;

    line-height:1.7;
}

.restart{
    margin-top:25px;
}

/* =========================
   FOOTER
========================= */

footer{
    padding:60px 8%;

    text-align:center;

    color:#5e6270;

    font-size:11px;

    border-top:1px solid rgba(255,255,255,.06);
}

footer strong{
    color:#9689e4;
}

/* =========================
   RESPONSIVO
========================= */

@media(max-width:900px){

    nav{
        display:none;
    }

    .hero{
        grid-template-columns:1fr;
    }

    .visual{
        height:400px;
    }

    .cards{
        grid-template-columns:1fr;
    }

    .stats{
        grid-template-columns:1fr 1fr;
    }

    .insomnia{
        grid-template-columns:1fr;
    }
}

@media(max-width:550px){

    header{
        padding:0 5%;
    }

    .header-btn{
        display:none;
    }

    .hero{
        padding-left:5%;
        padding-right:5%;
    }

    .hero h1{
        letter-spacing:-3px;
    }

    .buttons{
        flex-direction:column;
    }

    .btn{
        width:100%;
    }

    .moon{
        width:230px;
        height:230px;
    }

    .orbit{
        width:330px;
    }

    .stats{
        grid-template-columns:1fr;
    }

    .quiz{
        padding:25px 20px;
    }

    .question{
        font-size:20px;
    }
}

</style>
</head>


<body>


<!-- ESTRELAS -->

<div class="stars">

    <span class="star s1">✦</span>
    <span class="star s2">✦</span>
    <span class="star s3">✦</span>
    <span class="star s4">✦</span>
    <span class="star s5">✦</span>
    <span class="star s6">✦</span>
    <span class="star s7">✦</span>

</div>


<!-- =========================
     HEADER
========================= -->

<header>

    <div class="logo">

        <div class="logo-icon">
            ☾
        </div>

        SONO

    </div>


    <nav>

        <button onclick="irPara('inicio')">
            Início
        </button>

        <button onclick="irPara('ciencia')">
            Ciência
        </button>

        <button onclick="irPara('insonia')">
            Insônia
        </button>

        <button onclick="irPara('quiz')">
            Quiz
        </button>

    </nav>


    <button
        class="header-btn"
        onclick="irPara('quiz')"
    >
        Testar conhecimentos →
    </button>

</header>


<!-- =========================
     HERO
========================= -->

<section
    class="hero"
    id="inicio"
>

    <div>

        <div class="badge">

            <span class="dot"></span>

            PROJETO DE CIÊNCIAS

        </div>


        <h1>

            O universo<br>

            do
            <span class="gradient">
                sono.
            </span>

        </h1>


        <p>

            Você já parou para pensar no que acontece
            enquanto dormimos? Descubra como o sono
            funciona, por que ele é essencial para o nosso
            corpo e como a insônia pode afetar nossa vida.

        </p>


        <div class="buttons">

            <button
                class="btn primary"
                onclick="irPara('ciencia')"
            >
                Explorar o site
            </button>


            <button
                class="btn secondary"
                onclick="irPara('quiz')"
            >
                Fazer o quiz
            </button>

        </div>

    </div>


    <div class="visual">

        <div class="orbit"></div>


        <div class="moon">

            <div class="crater c1"></div>

            <div class="crater c2"></div>

            <div class="crater c3"></div>

            <div class="crater c4"></div>

        </div>

    </div>

</section>


<!-- =========================
     CIÊNCIA
========================= -->

<section
    class="content-section"
    id="ciencia"
>

    <div class="label">
        01 — CIÊNCIA DO SONO
    </div>


    <h2 class="title">

        Dormir é muito mais
        importante do que parece.

    </h2>


    <p class="subtitle">

        Enquanto dormimos, nosso corpo e nosso cérebro
        continuam trabalhando. O sono participa de processos
        fundamentais para nossa saúde e para o funcionamento
        do organismo durante o dia.

    </p>


    <div class="cards">


        <div class="card">

            <div class="icon">
                🧠
            </div>

            <h3>
                Memória
            </h3>

            <p>
                Durante o sono, o cérebro organiza informações
                e ajuda a consolidar aquilo que aprendemos
                ao longo do dia.
            </p>

        </div>


        <div class="card">

            <div class="icon">
                ⚡
            </div>

            <h3>
                Energia
            </h3>

            <p>
                Uma boa noite de sono ajuda na recuperação
                do organismo e contribui para nossa disposição
                durante o dia.
            </p>

        </div>


        <div class="card">

            <div class="icon">
                🛡️
            </div>

            <h3>
                Saúde
            </h3>

            <p>
                O sono participa de processos importantes
                relacionados ao equilíbrio e funcionamento
                do organismo.
            </p>

        </div>

    </div>


    <div class="stats">


        <div class="stat">

            <div class="number">
                7–9h
            </div>

            <p>
                Faixa geralmente recomendada
                para adultos.
            </p>

        </div>


        <div class="stat">

            <div class="number">
                REM
            </div>

            <p>
                Uma das fases mais conhecidas
                do sono.
            </p>

        </div>


        <div class="stat">

            <div class="number">
                24h
            </div>

            <p>
                O ciclo circadiano acompanha
                nosso relógio biológico.
            </p>

        </div>


        <div class="stat">

            <div class="number">
                ~90m
            </div>

            <p>
                Duração aproximada de um
                ciclo de sono.
            </p>

        </div>


    </div>

</section>


<!-- =========================
     INSÔNIA
========================= -->

<section
    class="content-section"
    id="insonia"
>

    <div class="insomnia">


        <div>

            <div class="label">
                02 — INSÔNIA
            </div>


            <h2 class="title">

                Quando dormir
                se torna um desafio.

            </h2>


            <p class="subtitle">

                A insônia pode envolver dificuldade para
                iniciar ou manter o sono e pode prejudicar
                atividades do dia seguinte.

            </p>


            <div class="list">


                <div class="list-item">

                    <div class="check">
                        ✓
                    </div>

                    <div>

                        <h4>
                            Dificuldade para dormir
                        </h4>

                        <p>
                            Demorar muito para conseguir
                            adormecer.
                        </p>

                    </div>

                </div>


                <div class="list-item">

                    <div class="check">
                        ✓
                    </div>

                    <div>

                        <h4>
                            Despertares durante a noite
                        </h4>

                        <p>
                            O sono pode ser interrompido
                            várias vezes.
                        </p>

                    </div>

                </div>


                <div class="list-item">

                    <div class="check">
                        ✓
                    </div>

                    <div>

                        <h4>
                            Cansaço durante o dia
                        </h4>

                        <p>
                            Uma noite ruim pode afetar
                            concentração e disposição.
                        </p>

                    </div>

                </div>


            </div>

        </div>


        <div class="dark-box">

            <h3>
                O que pode atrapalhar?
            </h3>

            <p>
                Alguns hábitos e fatores do ambiente
                podem dificultar uma boa noite de descanso.
            </p>


            <div class="bar-item">

                <div class="bar-top">
                    <span>Estresse</span>
                    <span>Alto</span>
                </div>

                <div class="bar">
                    <span style="width:85%"></span>
                </div>

            </div>


            <div class="bar-item">

                <div class="bar-top">
                    <span>Uso de telas</span>
                    <span>Alto</span>
                </div>

                <div class="bar">
                    <span style="width:75%"></span>
                </div>

            </div>


            <div class="bar-item">

                <div class="bar-top">
                    <span>Rotina irregular</span>
                    <span>Médio</span>
                </div>

                <div class="bar">
                    <span style="width:58%"></span>
                </div>

            </div>


            <div class="bar-item">

                <div class="bar-top">
                    <span>Ambiente inadequado</span>
                    <span>Médio</span>
                </div>

                <div class="bar">
                    <span style="width:45%"></span>
                </div>

            </div>

        </div>

    </div>

</section>


<!-- =========================
     QUIZ
========================= -->

<section
    class="quiz-section"
    id="quiz"
>

    <div class="label">
        03 — QUIZ INTERATIVO
    </div>


    <h2 class="title">

        Você realmente
        entende de sono?

    </h2>


    <p class="subtitle">

        Responda às 5 perguntas e descubra
        quanto você aprendeu.

    </p>


    <div class="quiz">


        <!-- QUIZ -->

        <div id="quizContent">


            <div class="progress">

                <div
                    class="progress-bar"
                    id="progress"
                ></div>

            </div>


            <div
                class="question-number"
                id="questionNumber"
            >
                PERGUNTA 1 DE 5
            </div>


            <div
                class="question"
                id="question"
            ></div>


            <div
                class="answers"
                id="answers"
            ></div>


        </div>


        <!-- RESULTADO -->

        <div
            class="result"
            id="result"
        >

            <div class="result-icon">
                🌙
            </div>


            <h2>
                Quiz concluído!
            </h2>


            <div
                class="score"
                id="score"
            ></div>


            <div
                class="message"
                id="message"
            ></div>


            <button
                class="btn primary restart"
                type="button"
                onclick="reiniciarQuiz()"
            >
                ↻ Refazer quiz
            </button>

        </div>

    </div>

</section>


<!-- =========================
     FOOTER
========================= -->

<footer>

    <strong>SONO</strong>

    <br><br>

    Explorando a ciência por trás
    de uma boa noite de sono.

    <br><br>

    Projeto educacional • Feira de Ciências

</footer>


<script>

/* =====================================================
   NAVEGAÇÃO
===================================================== */

function irPara(id){

    const elemento =
        document.getElementById(id);

    if(elemento){

        elemento.scrollIntoView({
            behavior:"smooth",
            block:"start"
        });

    }

}


/* =====================================================
   PERGUNTAS
===================================================== */

const perguntas = [

    {
        texto:
        "Quantas horas de sono são geralmente recomendadas para um adulto?",

        opcoes:[
            "2 a 4 horas",
            "4 a 5 horas",
            "7 a 9 horas",
            "12 a 14 horas"
        ],

        correta:2
    },


    {
        texto:
        "Qual destas é uma fase do sono?",

        opcoes:[
            "REM",
            "RGB",
            "CPU",
            "HTML"
        ],

        correta:0
    },


    {
        texto:
        "O que pode ser um sinal de insônia?",

        opcoes:[
            "Dormir rapidamente todas as noites",
            "Dificuldade para iniciar ou manter o sono",
            "Acordar naturalmente pela manhã",
            "Ter sonhos durante a noite"
        ],

        correta:1
    },


    {
        texto:
        "Qual hábito pode prejudicar a qualidade do sono?",

        opcoes:[
            "Manter horários regulares",
            "Deixar o quarto silencioso",
            "Usar telas por muito tempo antes de dormir",
            "Criar uma rotina de sono"
        ],

        correta:2
    },


    {
        texto:
        "Por que o sono é importante para o cérebro?",

        opcoes:[
            "Porque durante o sono o cérebro deixa de funcionar",
            "Porque o cérebro organiza informações e ajuda na memória",
            "Porque o cérebro não precisa de energia durante o sono",
            "Porque dormir elimina completamente o estresse"
        ],

        correta:1
    }

];


let perguntaAtual = 0;

let pontos = 0;


/* =====================================================
   MOSTRAR PERGUNTA
===================================================== */

function mostrarPergunta(){

    const pergunta =
        perguntas[perguntaAtual];


    document.getElementById(
        "questionNumber"
    ).textContent =
        "PERGUNTA " +
        (perguntaAtual + 1) +
        " DE " +
        perguntas.length;


    document.getElementById(
        "question"
    ).textContent =
        pergunta.texto;


    document.getElementById(
        "progress"
    ).style.width =
        (
            ((perguntaAtual + 1)
            / perguntas.length)
            * 100
        ) + "%";


    const container =
        document.getElementById(
            "answers"
        );


    /*
       APAGA AS OPÇÕES DA
       PERGUNTA ANTERIOR
    */

    container.innerHTML = "";


    /*
       CRIA AS NOVAS OPÇÕES
    */

    pergunta.opcoes.forEach(
        function(opcao,index){

            const botao =
                document.createElement(
                    "button"
                );


            botao.type = "button";

            botao.className =
                "answer";

            botao.textContent =
                opcao;


            botao.onclick =
                function(){

                    responder(
                        index,
                        botao
                    );

                };


            container.appendChild(
                botao
            );

        }
    );

}


/* =====================================================
   RESPONDER
===================================================== */

function responder(
    escolhida,
    botaoClicado
){

    const pergunta =
        perguntas[perguntaAtual];


    const botoes =
        document.querySelectorAll(
            ".answer"
        );


    /*
       NÃO DEIXAR CLICAR DUAS VEZES
    */

    botoes.forEach(
        function(botao){

            botao.disabled = true;

        }
    );


    /*
       ACERTOU
    */

    if(
        escolhida ===
        pergunta.correta
    ){

        botaoClicado.classList.add(
            "correct"
        );

        pontos++;

    }

    /*
       ERROU
    */

    else{

        botaoClicado.classList.add(
            "wrong"
        );


        botoes[
            pergunta.correta
        ].classList.add(
            "correct"
        );

    }


    /*
       ESPERA E VAI PARA
       A PRÓXIMA PERGUNTA
    */

    setTimeout(
        function(){

            perguntaAtual++;


            if(
                perguntaAtual <
                perguntas.length
            ){

                mostrarPergunta();

            }

            else{

                terminarQuiz();

            }

        },
        900
    );

}


/* =====================================================
   TERMINAR QUIZ
===================================================== */

function terminarQuiz(){

    document.getElementById(
        "quizContent"
    ).style.display = "none";


    document.getElementById(
        "result"
    ).style.display = "block";


    document.getElementById(
        "progress"
    ).style.width = "100%";


    document.getElementById(
        "score"
    ).textContent =
        "Você acertou " +
        pontos +
        " de " +
        perguntas.length +
        " perguntas.";


    let mensagem = "";


    if(pontos === 5){

        mensagem =
            "🏆 Perfeito! Você domina o conteúdo sobre o sono.";

    }

    else if(pontos === 4){

        mensagem =
            "🌟 Excelente! Você conhece bastante sobre o sono.";

    }

    else if(pontos === 3){

        mensagem =
            "👍 Muito bom! Você já aprendeu bastante.";

    }

    else if(pontos >= 1){

        mensagem =
            "📚 Bom começo! Explore novamente o conteúdo.";

    }

    else{

        mensagem =
            "🌙 Parece que está na hora de aprender mais sobre o sono.";

    }


    document.getElementById(
        "message"
    ).textContent =
        mensagem;

}


/* =====================================================
   REINICIAR
===================================================== */

function reiniciarQuiz(){

    perguntaAtual = 0;

    pontos = 0;


    document.getElementById(
        "quizContent"
    ).style.display = "block";


    document.getElementById(
        "result"
    ).style.display = "none";


    mostrarPergunta();


    irPara("quiz");

}


/* =====================================================
   INICIAR
===================================================== */

mostrarPergunta();

</script>


</body>
</html>
