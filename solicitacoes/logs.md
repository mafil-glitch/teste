# Como resolver logs que pararam

Logs de Discord param por vários motivos: webhook expirado, permissão removida ou problema pós-RR. Diagnostique antes de reportar.

---

## Checklist de diagnóstico

* [ ] O log está parado há mais de 15 minutos (não é lentidão pontual)
* [ ] Identifiquei o nome exato do canal de log que parou
* [ ] Anotei o horário da última mensagem registrada no log
* [ ] Verifiquei se o problema coincidiu com um RR ou reinício

---

## Tipo de ticket

```
Categoria: Logs / Discord → Log parado
```

---

## Modelo de ticket

```
Canal de log: 
Horário do último registro: 
Após qual evento parou: [ ] RR  [ ] Atualização  [ ] Sem evento identificado
Observações: 
```

---

## Evidência

> 📸 **Insira aqui:** print do canal de log mostrando onde parou (última mensagem registrada com horário visível)

---

{% hint style="info" %}
**O que informar:** Nome do canal de log, horário do último registro, e após qual evento ele parou (RR, script novo, atualização etc.).
{% endhint %}

{% hint style="warning" %}
**Atenção:** Logs que param após RR são comuns — sempre faça o check pós-RR antes de abrir ticket, pois pode ser resolvido no processo padrão.
{% endhint %}
