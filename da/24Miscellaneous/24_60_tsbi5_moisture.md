<link rel="stylesheet" href="../style.css">

# tsbi5 - Fugt

Fanebladet Moisture indeholder forskellige muligheder for at definere forudsætningerne for fugtberegningen af bygningens konstruktioner i den følgende simulering.

<figure id="center_img">
<img src="./assets/TS5-FUGT.JPG" alt="I fanebladet 'Moisture' angives forudsætningerne for fugtberegningerne af bygningens konstruktioner.">
<figcaption>I fanebladet "Moisture" angives forudsætningerne for fugtberegningerne af bygningens konstruktioner.</figcaption>
</figure>

Til venstre vises en oversigt over alle bygningens konstruktioner, som findes i en termisk zone, og dermed indgår i fugtberegningen. Når en konstruktion vælges i oversigten, vises denne konstruktions lagdeling fra side 1 til side 2. For hvert lag vises lagets startrelative fugtindhold (RH %), lagets tykkelse (m) og bygningsmaterialet. Et lag vil som standard have det relative fugtindhold, som er angivet ovenfor i *Default Initial Properties* RH, %. Værdien kan ændres ved at klikke på det aktuelle lags RH, % og indtaste – når feltet er indrammet – en ny værdi (heltal). De indtastede ændringer af relativt fugtindhold i forhold til standardværdien kan fortrydes ved et klik på *Use Default*-knappen.

For hver konstruktion i oversigten findes et afkrydsningsfelt, som angiver, om den pågældende konstruktion medtages i simuleringsloggen på timebasis. For en afkrydset konstruktion medtages det relative fugtindhold og det absolutte fugtindhold gennem konstruktionens laginddelinger. **For at en konstruktions timeværdier gemmes, forudsættes det, at Constructions under Save in Log er valgt i fanebladet Options.** Afkrydsningsfelterne for alle konstruktionerne kan inverteres ved at klikke på *Invert Check*-boksen.

*Default Initial Properties* I denne gruppe af data angives dels, hvorledes de enkelte konstruktioner automatisk skal underopdeles i kontrolvolumener under simuleringen, og dels konstruktionernes starttilstand.

For et konstruktionsmateriale, som vender mod et rum, kan der beregnes en teoretisk mindste tykkelse dt af det første kontrolvolumen. Tykkelsen af det første lag bliver den procentdel af dt, som er angivet i feltet *First Layer*. Tykkelsen af de følgende lag øges gradvis med en faktor, indtil tykkelsen bliver *Layer thick* (m), som angivet under fanebladet *Options*. Denne faktor angives i feltet *Factor*.

Begyndelsestemperaturen af alle konstruktioner angives i feltet *Temp*.

Begyndelsesrelativt fugtindhold angives i feltet *RH*, som anvendes for alle konstruktioner, med mindre andet er valgt, som beskrevet ovenfor.

Når fugtberegningen er slået til, indgår det bundne vand i konstruktionernes varmekapacitet i den termiske beregning: c<sub>p</sub> = c<sub>p0</sub> + u·c<sub>w</sub>, hvor c<sub>p0</sub> er det tørre materiales specifikke varmekapacitet, u er fugtindholdet (kg/kg) og c<sub>w</sub> = 4180 J/kgK er vands specifikke varmekapacitet. Kun flydende vand regnes med. Se også [Detailed moisture balance](../20The_Mathematical_Basis/20_05_Detailed_Moisture_balance.md).

 <br>

Se også:

*   [Faneblad *Options*](../13tsbi5_thermal_simulation/13_02_tsbi5_options.md)

*   [Faneblad *Simulation*](../13tsbi5_thermal_simulation/13_04_tsbi5_simulation.md)

*   [Faneblad *HeatBalance*](../13tsbi5_thermal_simulation/13_07_tsbi5_HeatBalance.md)

*   [Faneblad *Parametres*](../13tsbi5_thermal_simulation/13_08_tsbi5_Parameters.md)

*   [Faneblad *Tables*](../13tsbi5_thermal_simulation/13_09_tsbi5_Tables.md)
