
# Montagem do Protótipo com ESP32

Neste projeto, utilizamos um **ESP32** para controlar um protótipo composto por um **LED**, um **sensor LDR** (Light Dependent Resistor), e dois resistores. A seguir estão as instruções e detalhes de montagem.

## Problema de Reconhecimento do ESP32

Caso o **ESP32** não seja reconhecido pela porta de entrada no sistema, execute o seguinte comando no terminal para carregar o módulo necessário:

```bash
sudo modprobe cp210x
```

## Componentes do Protótipo

- **LED**
- **Sensor LDR**
- **2 Resistores**
  
### Pinos Utilizados

- **LED**: Conectado ao pino GPIO **26**
- **LDR**: Conectado ao pino GPIO **14**

## Visualização do Protótipo

Você pode visualizar a montagem do protótipo na imagem a seguir:

<p style="text-align: center;">
  <img src="https://github.com/user-attachments/assets/e3717ac7-9187-417f-9e53-cf9848d19ff3" alt="Protótipo com ESP32" style="width: 50%;>
</p>
