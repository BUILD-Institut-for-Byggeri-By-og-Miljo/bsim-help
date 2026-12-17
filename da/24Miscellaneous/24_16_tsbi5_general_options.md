<link rel="stylesheet" href="../style.css">

# tsbi5 general options

**OBS:** Standardværdier bør <span id="red_text">**kun** </span> ændres med stor forsigtighed! Når der klikkes "OK" gemmes de aktuelle værdier og benyttes i <span id="red_text">**ALLE** </span> simuleringer indtil de ændres igen.

<br>

Reset

*   Ved klik på *Reset*-knappen skifter parametrene tilbage til standardværdierne som er indlejret i BSim.

<figure id="center_img">
<img src="./assets/stdvalues1.gif" alt="Fanebladet General under tsbi5 options.">
<figcaption>Fanebladet General under tsbi5 options.</figcaption>
</figure>


Initial Construction Properties:

*   *Temp*: Temperaturen af alle lag i konstruktionerne ved starten af en simulering. Har betydning for den hastighed hvormed der opnås stabilitet inden den egentlige simulering starter.

*   *Moisture*: Fugtindholdet i alle lag i konstruktionerne ved starten af en simulering.

Stabilisation before simulation

*   *Max Iterations*: Indikerer med maksimale antal iterationer (dage) som gennemløbes for at opnå stabilitet inden start af den egentlige simulering. Simuleringen starter når [stabilitetskriteriet](../24Miscellaneous/24_17_Stability_criterion_for_starting_simulations.md) for temperaturen eller det maksimale antal iterationer nås.

Time Step Results

*   *Save Time Step Results*: Når feltet er afkrydset, gemmes resultaterne for hvert tidsskridt i filen *&lt;model&gt;_steps.txt* i samme mappe som modellen. Den almindelige resultatlog med timeværdier ændres ikke.

*   *Parameter List*: Vælger, hvilke parametre der kommer med i filen. Listen indeholder modellens parameterlister og øverst *(All results)*. Med *(All results)*, eller hvis ingen af listens parametre findes i resultatloggen, kommer alle parametre i resultatloggen med. Hvilke grupper der er i resultatloggen, vælges under *Save in Log* på [*Options* fanebladet](../13tsbi5_thermal_simulation/13_02_tsbi5_options.md).

Filen *&lt;model&gt;_steps.txt* er en tabulatorsepareret tekstfil med én række pr. tidsskridt:

*   De første kolonner er *Year*, *Month*, *Day*, *Hour* og *Step* (tidsskridtets nummer i timen). Derefter følger én kolonne pr. parameter med parameterens navn, objekt og enhed i overskriften.

*   Decimaltegnet er punktum, og værdierne er i samme enheder som på [*Tables* fanebladet](../13tsbi5_thermal_simulation/13_09_tsbi5_Tables.md).

*   Parametre, der først beregnes ved timens slutning, har et tomt felt.

*   For parametre, der i resultatloggen er middelværdier eller summer over timen, svarer gennemsnittet af timens tidsskridt til timeværdien. For øjebliksværdier svarer værdien i timens sidste tidsskridt til timeværdien.

Diffuse Solar Radiation Transmittance

*   Feltet *Fraction* er fjernet fra fanebladet i version 8.26.11.25. Fordelingen af diffus sol gennem indvendige vinduer afhænger kun af modellen.

