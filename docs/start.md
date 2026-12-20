# FlightMortem · ArduPilot / PX4 / Betaflight

[English](../README.md) · [简体中文](#zh-cn) · [Español](#es) · [Português (Brasil)](#pt-br) · [Français](#fr) · [العربية](#ar)

<a id="zh-cn"></a>

## 简体中文

使用电子表格时，请在 GitHub 上打开[离线转换器](battery.html)，选择 **Download raw file**，然后用浏览器打开下载的文件。依次粘贴时间（秒）、电池组电压（伏）和放电电流（安）三列，至少四行。请先核对 JSON，只有运行页面中的命令才会发送读数。

[打开电池示例](https://www.raymonddeoliveira.com/software/flightmortem)或运行以下命令。免费服务仅接收四组模拟电压和电流数据，不需要上传飞行日志。

```sh
curl -q -fsS --max-time 15 https://flightmortem-mcp.raymond-deoliveira.workers.dev/mcp \
  -H 'Content-Type: application/json' --data-binary @- <<'JSON'
{
  "jsonrpc": "2.0", "id": 1, "method": "tools/call",
  "params": {"name": "fm_power_health", "arguments": {"telemetry": {"battery": [
    {"t_s": 0, "voltage_v": 25.0,  "current_a": 0},
    {"t_s": 1, "voltage_v": 24.75, "current_a": 10},
    {"t_s": 2, "voltage_v": 24.5,  "current_a": 20},
    {"t_s": 3, "voltage_v": 24.25, "current_a": 30}
  ]}}}
}
JSON
```

查看 `result.structuredContent`。电流从 0 A 升至 30 A 时，电压从 25 V 降至 24.25 V。压降 `sag_pct` 为 3%，估算内阻 `r_int_mohm` 为 25 mΩ。若内阻为 `null`，请查看 `warnings`。真实日志可能包含位置数据，请仅发送可共享的文件。

<a id="es"></a>

## Español

Para usar una hoja de cálculo, abre el [conversor sin conexión](battery.html) en GitHub, elige **Download raw file** y abre el archivo en tu navegador. Pega al menos cuatro filas con tres columnas en este orden — segundos, voltios de la batería y amperios de descarga. Revisa el JSON. Solo el comando de la página envía los datos.

[Abre el ejemplo de batería](https://www.raymonddeoliveira.com/software/flightmortem) o ejecuta este comando. El servicio gratuito recibe cuatro pares simulados de tensión y corriente. No necesitas subir tu registro de vuelo.

```sh
curl -q -fsS --max-time 15 https://flightmortem-mcp.raymond-deoliveira.workers.dev/mcp \
  -H 'Content-Type: application/json' --data-binary @- <<'JSON'
{
  "jsonrpc": "2.0", "id": 1, "method": "tools/call",
  "params": {"name": "fm_power_health", "arguments": {"telemetry": {"battery": [
    {"t_s": 0, "voltage_v": 25.0,  "current_a": 0},
    {"t_s": 1, "voltage_v": 24.75, "current_a": 10},
    {"t_s": 2, "voltage_v": 24.5,  "current_a": 20},
    {"t_s": 3, "voltage_v": 24.25, "current_a": 30}
  ]}}}
}
JSON
```

En `result.structuredContent`, la tensión cae de 25 a 24,25 V al subir la corriente de 0 a 30 A. La caída (`sag_pct`) es del 3 % y la resistencia interna estimada (`r_int_mohm`) es de 25 mΩ. Si aparece `null`, consulta `warnings`. Los registros reales pueden incluir ubicaciones. Envía solo archivos que puedas compartir.

<a id="pt-br"></a>

## Português (Brasil)

Para usar uma planilha, abra o [conversor offline](battery.html) no GitHub, escolha **Download raw file** e abra o arquivo no navegador. Cole pelo menos quatro linhas com três colunas na ordem indicada — segundos, tensão da bateria em volts e corrente de descarga em amperes. Confira o JSON. Só o comando da página envia os dados.

[Abra o exemplo de bateria](https://www.raymonddeoliveira.com/software/flightmortem) ou execute o comando abaixo. O serviço gratuito recebe quatro pares simulados de tensão e corrente. Você não precisa enviar seu registro de voo.

```sh
curl -q -fsS --max-time 15 https://flightmortem-mcp.raymond-deoliveira.workers.dev/mcp \
  -H 'Content-Type: application/json' --data-binary @- <<'JSON'
{
  "jsonrpc": "2.0", "id": 1, "method": "tools/call",
  "params": {"name": "fm_power_health", "arguments": {"telemetry": {"battery": [
    {"t_s": 0, "voltage_v": 25.0,  "current_a": 0},
    {"t_s": 1, "voltage_v": 24.75, "current_a": 10},
    {"t_s": 2, "voltage_v": 24.5,  "current_a": 20},
    {"t_s": 3, "voltage_v": 24.25, "current_a": 30}
  ]}}}
}
JSON
```

Em `result.structuredContent`, a tensão cai de 25 para 24,25 V quando a corrente sobe de 0 para 30 A. A queda (`sag_pct`) é de 3% e a resistência interna estimada (`r_int_mohm`) é de 25 mΩ. Se o valor for `null`, consulte `warnings`. Os registros reais podem conter dados de localização. Envie apenas arquivos que possa compartilhar.

<a id="fr"></a>

## Français

Pour utiliser un tableur, ouvrez le [convertisseur hors ligne](battery.html) sur GitHub, choisissez **Download raw file** et ouvrez le fichier dans votre navigateur. Collez au moins quatre lignes avec les secondes, la tension de la batterie en volts et le courant de décharge en ampères, dans cet ordre. Vérifiez le JSON. Seule la commande de la page envoie les relevés.

[Ouvrez l’exemple de batterie](https://www.raymonddeoliveira.com/software/flightmortem) ou exécutez cette commande. Le service gratuit reçoit quatre couples de tension et de courant simulés. Aucun journal de vol à fournir.

```sh
curl -q -fsS --max-time 15 https://flightmortem-mcp.raymond-deoliveira.workers.dev/mcp \
  -H 'Content-Type: application/json' --data-binary @- <<'JSON'
{
  "jsonrpc": "2.0", "id": 1, "method": "tools/call",
  "params": {"name": "fm_power_health", "arguments": {"telemetry": {"battery": [
    {"t_s": 0, "voltage_v": 25.0,  "current_a": 0},
    {"t_s": 1, "voltage_v": 24.75, "current_a": 10},
    {"t_s": 2, "voltage_v": 24.5,  "current_a": 20},
    {"t_s": 3, "voltage_v": 24.25, "current_a": 30}
  ]}}}
}
JSON
```

Dans `result.structuredContent`, la tension passe de 25 à 24,25 V quand le courant passe de 0 à 30 A. La chute (`sag_pct`) atteint 3 % et la résistance interne estimée (`r_int_mohm`) vaut 25 mΩ. Si la valeur est `null`, consultez `warnings`. Un journal réel peut contenir des positions GPS. Envoyez uniquement les fichiers que vous pouvez partager.

<a id="ar"></a>

## العربية

لاستخدام جدول بيانات، افتح [المحوّل الذي يعمل دون اتصال](battery.html) على GitHub واختر **Download raw file** ثم افتح الملف في المتصفح. الصق أربعة صفوف على الأقل تضم بالترتيب الوقت بالثواني وجهد البطارية بالفولت وتيار التفريغ بالأمبير. راجع بيانات JSON. لا تُرسل القراءات إلا عند تشغيل الأمر الموضّح في الصفحة.

[افتح مثال البطارية](https://www.raymonddeoliveira.com/software/flightmortem) أو شغّل الأمر التالي. تستقبل الخدمة المجانية أربع قراءات محاكاة للجهد والتيار دون الحاجة إلى رفع سجل رحلتك.

```sh
curl -q -fsS --max-time 15 https://flightmortem-mcp.raymond-deoliveira.workers.dev/mcp \
  -H 'Content-Type: application/json' --data-binary @- <<'JSON'
{
  "jsonrpc": "2.0", "id": 1, "method": "tools/call",
  "params": {"name": "fm_power_health", "arguments": {"telemetry": {"battery": [
    {"t_s": 0, "voltage_v": 25.0,  "current_a": 0},
    {"t_s": 1, "voltage_v": 24.75, "current_a": 10},
    {"t_s": 2, "voltage_v": 24.5,  "current_a": 20},
    {"t_s": 3, "voltage_v": 24.25, "current_a": 30}
  ]}}}
}
JSON
```

في `result.structuredContent` ينخفض الجهد من 25 إلى 24.25 فولت مع ارتفاع التيار من صفر إلى 30 أمبير. يبلغ هبوط الجهد `sag_pct` نسبة 3% وتُقدّر المقاومة الداخلية `r_int_mohm` بنحو 25 ملي أوم. إذا ظهرت القيمة `null` فراجع `warnings`. قد تتضمن السجلات الحقيقية بيانات الموقع. أرسل فقط ما يمكنك مشاركته.
