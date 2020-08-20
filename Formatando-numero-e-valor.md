# JS

    let valor = parseFloat(35.50)
    let imposto = parseFloat(5.22)
    let total = valor + imposto
    let totalReais = total.toLocaleString('pt-BR', { minimumFractionDigits: 2, maximumFractionDigits:2})