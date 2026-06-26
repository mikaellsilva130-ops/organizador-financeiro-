<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Gerenciador Financeiro - Regra 50/30/20</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        body {
            background: linear-gradient(135deg, #0f172a 0%, #1e1b4b 100%);
            min-height: 100vh;
        }
        .glass-card {
            background: rgba(255, 255, 255, 0.03);
            backdrop-filter: blur(12px);
            -webkit-backdrop-filter: blur(12px);
            border: 1px solid rgba(255, 255, 255, 0.08);
        }
    </style>
</head>
<body class="text-slate-100 font-sans antialiased py-10 px-4">

    <div class="max-w-4xl mx-auto">
        <header class="text-center mb-10">
            <h1 class="text-4xl font-extrabold tracking-tight bg-clip-text text-transparent bg-gradient-to-r from-emerald-400 to-cyan-400 mb-2">
                <i class="fa-solid fa-wallet mr-2"></i>Planejador Financeiro 50/30/20
            </h1>
            <p class="text-slate-400 max-w-md mx-auto text-sm sm:text-base">
                Divida sua renda líquida e descubra o quanto você deveria gastar em cada categoria para ter uma vida financeira saudável.
            </p>
        </header>

        <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
            <div class="md:col-span-1 space-y-6">
                <div class="glass-card rounded-2xl p-6 shadow-xl">
                    <h2 class="text-xl font-semibold text-white mb-4 flex items-center gap-2">
                        <i class="fa-solid fa-coins text-emerald-400"></i> Renda Mensal
                    </h2>
                    <label for="income" class="block text-xs font-medium text-slate-400 uppercase tracking-wider mb-2">
                        Sua Renda Líquida Total (R$)
                    </label>
                    <div class="relative rounded-lg shadow-sm">
                        <div class="pointer-events-none absolute inset-y-0 left-0 flex items-center pl-3">
                            <span class="text-slate-500 sm:text-sm">R$</span>
                        </div>
                        <input type="number" id="income" value="5000" min="0" step="100"
                            class="block w-full rounded-xl border-0 bg-slate-900/50 py-3 pl-10 pr-3 text-white placeholder-slate-500 focus:ring-2 focus:ring-emerald-500 focus:outline-none font-medium text-lg transition-all"
                            placeholder="0,00" oninput="calculateBudget()">
                    </div>
                    <p class="mt-3 text-xs text-slate-500 leading-relaxed">
                        Insira o valor que você realmente recebe limpo (após descontos de impostos, VT, VR, etc).
                    </p>
                </div>
            </div>

            <div class="md:col-span-2 space-y-6">
                <div class="grid grid-cols-1 sm:grid-cols-3 gap-4">
                    
                    <div class="glass-card rounded-2xl p-5 border-t-4 border-t-emerald-500 shadow-lg relative overflow-hidden">
                        <div class="absolute -right-4 -bottom-4 text-emerald-500/10 text-7xl font-bold">50%</div>
                        <div class="flex items-center justify-between mb-2">
                            <span class="text-xs font-bold uppercase text-slate-400 tracking-wider">Necessidades</span>
                            <span class="px-2 py-0.5 rounded text-[10px] font-semibold bg-emerald-500/20 text-emerald-400">50%</span>
                        </div>
                        <p class="text-2xl font-bold text-white mb-1" id="needs-val">R$ 2.500,00</p>
                        <p class="text-xs text-slate-400">Aluguel, contas, mercado, saúde, transporte.</p>
                    </div>

                    <div class="glass-card rounded-2xl p-5 border-t-4 border-t-cyan-500 shadow-lg relative overflow-hidden">
                        <div class="absolute -right-4 -bottom-4 text-cyan-500/10 text-7xl font-bold">30%</div>
                        <div class="flex items-center justify-between mb-2">
                            <span class="text-xs font-bold uppercase text-slate-400 tracking-wider">Desejos</span>
                            <span class="px-2 py-0.5 rounded text-[10px] font-semibold bg-cyan-500/20 text-cyan-400">30%</span>
                        </div>
                        <p class="text-2xl font-bold text-white mb-1" id="wants-val">R$ 1.500,00</p>
                        <p class="text-xs text-slate-400">Restaurantes, lazer, assinaturas, compras, hobbies.</p>
                    </div>

                    <div class="glass-card rounded-2xl p-5 border-t-4 border-t-fuchsia-500 shadow-lg relative overflow-hidden">
                        <div class="absolute -right-4 -bottom-4 text-fuchsia-500/10 text-7xl font-bold">20%</div>
                        <div class="flex items-center justify-between mb-2">
                            <span class="text-xs font-bold uppercase text-slate-400 tracking-wider">Futuro</span>
                            <span class="px-2 py-0.5 rounded text-[10px] font-semibold bg-fuchsia-500/20 text-fuchsia-400">20%</span>
                        </div>
                        <p class="text-2xl font-bold text-white mb-1" id="savings-val">R$ 1.000,00</p>
                        <p class="text-xs text-slate-400">Investimentos, reserva de emergência, quitar dívidas.</p>
                    </div>

                </div>

                <div class="glass-card rounded-2xl p-6 shadow-xl">
                    <h3 class="text-sm font-semibold text-slate-300 mb-4 flex items-center gap-2">
                        <i class="fa-solid fa-chart-pie text-cyan-400"></i> Distribuição Visual do seu Dinheiro
                    </h3>
                    <div class="w-full bg-slate-800 rounded-full h-5 overflow-hidden flex shadow-inner">
                        <div id="bar-needs" class="bg-gradient-to-r from-emerald-500 to-emerald-400 h-full transition-all duration-500" style="width: 50%;"></div>
                        <div id="bar-wants" class="bg-gradient-to-r from-cyan-500 to-cyan-400 h-full transition-all duration-500" style="width: 30%;"></div>
                        <div id="bar-savings" class="bg-gradient-to-r from-fuchsia-500 to-fuchsia-400 h-full transition-all duration-500" style="width: 20%;"></div>
                    </div>
                    <div class="flex flex-wrap gap-4 justify-center mt-4 text-xs font-medium text-slate-400">
                        <span class="flex items-center gap-1.5"><span class="w-3 h-3 rounded-full bg-emerald-500"></span> Necessidades</span>
                        <span class="flex items-center gap-1.5"><span class="w-3 h-3 rounded-full bg-cyan-500"></span> Desejos Pessoais</span>
                        <span class="flex items-center gap-1.5"><span class="w-3 h-3 rounded-full bg-fuchsia-500"></span> Poupança / Investimentos</span>
                    </div>
                </div>
            </div>
        </div>

        <footer class="mt-12 text-center text-xs text-slate-500">
            <p>A regra 50/30/20 é um método popularizado por Elizabeth Warren para simplificar o orçamento familiar.</p>
            <p class="mt-1">Desenvolvido com foco em utilidade diária, privacidade e elegância.</p>
        </footer>
    </div>

    <script>
        function formatCurrency(value) {
            return value.toLocaleString('pt-BR', { style: 'currency', currency: 'BRL' });
        }

        function calculateBudget() {
            // Captura o valor do input
            const incomeInput = document.getElementById('income');
            let income = parseFloat(incomeInput.value);

            // Validação simples para evitar valores negativos ou vazios
            if (isNaN(income) || income < 0) {
                income = 0;
            }

            // Aplica os percentuais da regra 50/30/20
            const needs = income * 0.50;
            const wants = income * 0.30;
            const savings = income * 0.20;

            // Atualiza os valores na tela de forma dinâmica
            document.getElementById('needs-val').innerText = formatCurrency(needs);
            document.getElementById('wants-val').innerText = formatCurrency(wants);
            document.getElementById('savings-val').innerText = formatCurrency(savings);

            // Ajusta as barras de progresso caso o valor mude de zero para cima
            if (income === 0) {
                document.getElementById('bar-needs').style.width = '0%';
                document.getElementById('bar-wants').style.width = '0%';
                document.getElementById('bar-savings').style.width = '0%';
            } else {
                document.getElementById('bar-needs').style.width = '50%';
                document.getElementById('bar-wants').style.width = '30%';
                document.getElementById('bar-savings').style.width = '20%';
            }
        }

        // Executa o cálculo inicial assim que a página carrega
        window.onload = calculateBudget;
    </script>
</body>
</html>

