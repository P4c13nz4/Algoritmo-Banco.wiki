Welcome to the Algoritmo-Banco wiki!
Algoritmo:
1-Solicitar usuário;
	1.1-Ler Valor Usuario;
		1.1.1- SE o Valor VERDADEIRO ENTÃO pedir Senha;
		1.1.2-SE o valor é FALSO ENTÃO voltar ao Passo 1;
2-Solicitar senha;
	2.1-Ler Valor Senha;
		2.1.1-SE o valor VERDADEIRO ENTÃO mostra MENU;
		2.1.2-SE o valor FALSO ENTÃO mostra [SENHA INCORRETA] e volta Passo 1;
3-Mostrar MENU;
=============================================================================
====================|| B4NC0$  P4C13NZ4||=====================================
====================================By: Lucas Pacienza==========================
============================================================================= 
==| 01-SACAR DINHEIRO|=====|02-CONSULTA SALDO|=====|03-DEPOSITAR DINHEIRO|====
=============================|04-LOGOFF|=====================================
=============================================================================

	3.1-Ler Função Escolhida
		3.1.1-SE Função igual 01 ENTÃO VAI PARA    Saque;
			3.2-Exibe quantias disponíveis;
			3.2.1-Ler Quantia escolhida;
			3.3.3-Diminui quantia do SALDO
		3.1.2-SE Função igual 02 ENTÃO VAI PARA   Consulta;
			3.2. Exibe Saldo
		3.1.3-SE Função igual 03 ENTÃO VAI PARA   Deposito;
			3.2-Ler quantia depositada
			3.2.1-Somar SALDO+Quantia

