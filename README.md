# Enterprise Dual-ISP Failover (eBGP + OSPF + NAT + VLANs)

Laboratório de redes desenvolvido no **Cisco Packet Tracer** simulando uma arquitetura corporativa redundante conectada a duas operadoras distintas (Multi-Homed), garantindo alta disponibilidade, segmentação interna e políticas de segurança.

![Topologia da Rede](<img width="728" height="662" alt="Captura de tela 2026-12-04 190542" src="https://github.com/user-attachments/assets/de4b96d2-7d1b-428a-bcf3-93360b640b7b" />)

## Tecnologias e Protocolos Aplicados

* **eBGP (External BGP):** Fechamento de sessões entre o AS da empresa (`AS 65100`) e duas operadoras (`ISP-A - AS 65001` e `ISP-B - AS 65002`), com manipulação de saída via atributo `Weight`.
* **Rota Estática Flutuante:** Rota padrão de backup apontando para o `ISP-B` com Distância Administrativa `200` (maior que o eBGP `20`).
* **OSPF (Área 0):** Roteamento dinâmico interno entre borda e core, redistribuindo a rota padrão (`default-information originate`).
* **NAT Overload (PAT):** Tradução dos endereços privados das VLANs internas para o IP público de saída.
* **Router-on-a-Stick & VLANs:** Segmentação departamental entre **TI/Gerência (VLAN 10)** e **Financeiro (VLAN 20)**.
* **ACL Estendida:** Bloqueio de tráfego lateral entre o departamento Financeiro e a rede de TI, mantendo o acesso externo liberado.

## Plano de Endereçamento

| Dispositivo / Rede | Interface | Endereço IP / Máscara | Observação |
| :--- | :--- | :--- | :--- |
| **INTERNET-DNS** | `Fa0` | `8.8.8.8/24` | Servidor Público (`AS 65000`) |
| **ISP-A ↔ EDGE-R1** | `Gig0/2` ↔ `Gig0/0` | `200.10.1.0/30` | Link Principal (`AS 65001`) |
| **ISP-B ↔ EDGE-R1** | `Gig0/1` ↔ `Gig0/1` | `200.20.2.0/30` | Link Backup (`AS 65002`) |
| **EDGE-R1 ↔ CORE-R2** | `Gig0/2` ↔ `Gig0/0` | `172.16.1.0/30` | Backbone Interno (OSPF) |
| **VLAN 10 (TI)** | `Gig0/1.10` | `192.168.10.1/24` | Host `PC-TI`: `192.168.10.10` |
| **VLAN 20 (Financeiro)** | `Gig0/1.20` | `192.168.20.1/24` | Host `PC-FIN`: `192.168.20.10` |

## Como Testar

1. Baixe o arquivo `.pkt` deste repositório e abra no **Cisco Packet Tracer**.
2. No `PC-TI`, execute `tracert 8.8.8.8` para validar a saída principal pelo `ISP-A` (`200.10.1.1`).
3. No `PC-FIN`, execute `ping 192.168.10.10` para confirmar o bloqueio pela ACL e `ping 8.8.8.8` para validar o NAT.
4. No `EDGE-R1`, desligue a interface `GigabitEthernet0/0` (`shutdown`) e repita o `tracert 8.8.8.8` para observar a convergência automática para o `ISP-B` (`200.20.2.1`).
