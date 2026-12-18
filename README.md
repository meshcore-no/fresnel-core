# Fresnel Core

Planleggingsverktøy for **MeshCore-nett i Norge**. Du tegner i kartet og ser om linkene holder, hvor nodene når ut og hvor neste repeater bør stå. Terrenget kommer fra Kartverket.

![Fresnel Core med radiolink over Kvæfjorden og linkprofil med Fresnel-sone](bilder/fresnel-core.jpg)

**Nettside:** [www.meshcore.no](https://www.meshcore.no)

## Last ned

Siste versjon ligger under **[Releases](../../releases/latest)**.

| Plattform | Fil |
|---|---|
| Windows 10/11, installasjon | `FresnelCore-Setup-1.1.0-x64.exe` |
| Windows 10/11, uten installasjon | `FresnelCore-Portable-1.1.0-x64.exe` |
| Raspberry Pi 4/5 (64-bit) og annen Linux på ARM | `FresnelCore-1.1.0-arm64.AppImage` |
| Linux på PC (x64) | `FresnelCore-1.1.0-x86_64.AppImage` |
| Docker på Raspberry Pi (64-bit) | `FresnelCore-Docker-1.1.0-arm64.tar.gz` |
| Docker på PC | `FresnelCore-Docker-1.1.0-amd64.tar.gz` |

**Mac, iPhone og iPad:** [App Store](https://apps.apple.com/no/app/fresnel-core/id6846584669) · [Mac App Store](https://apps.apple.com/no/app/fresnel-core/id6846584669?platform=mac)

**Windows** viser en advarsel første gang fordi programmet ikke er signert: velg «Mer info» og «Kjør likevel».

**Linux og Raspberry Pi:** `chmod +x FresnelCore-1.1.0-*.AppImage`, og start fila.

**Docker:**
```bash
docker load < FresnelCore-Docker-1.1.0-arm64.tar.gz
docker run -d -p 8080:80 --restart unless-stopped --name fresnel-core fresnel-core:1.1.0-arm64
```
Åpne `http://<maskinen>:8080` i nettleseren. På PC bytter du `arm64` med `amd64`.

## Hva den gjør

- **Mitt nett:** se om alle nodene når hverandre, og få forslag når nettet ikke henger sammen.
- **Radiolinker:** terrengprofil med Fresnel-sone, linkbudsjett, skog og årstid, refleksjon fra vann og linker med flere hopp.
- **Høyde som trengs:** hvor mye en mast må heves for fri sikt.
- **Finn rute automatisk:** en kjede av repeatere mellom to punkter, helst via plasser som allerede har utstyr og strøm.
- **Dekningskart:** signal i dBm, margin eller «når / når ikke». Rundstrålende antenne eller retningsantenne.
- **Utvid nettet:** forslag til beste plass for neste repeater.
- **Sikt:** hva ser jeg herfra, med 3D-panorama.
- **MeshCore-profiler:** ferdige radio- og enhetsprofiler, med varsel om EU-grenser for effekt.
- **Felles nett:** en delt oversikt over faste noder og plasser med strøm og mast.
- **Hva hvis:** hva høyere mast, bedre antenne eller mer effekt gir.
- **Deling:** PDF-rapport, del-lenke, og tallene bak beregningen som CSV eller JSON.

## Felles nett

Faste MeshCore-noder og andre plasser med strøm og mast i Norge samles i én åpen fil: [meshcore-no/fresnel-core-nett](https://github.com/meshcore-no/fresnel-core-nett). Der kan du også [melde inn en plass eller node](https://github.com/meshcore-no/fresnel-core-nett/issues/new?template=ny-node.yml).

## Tilbakemeldinger

Feil og ønsker tas imot under [Issues](../../issues).

---

Terreng og stedsnavn © Kartverket (CC BY 4.0). Kart © OpenStreetMap-bidragsytere. Dette er et norsk fellesskapsprosjekt og ikke et offisielt MeshCore-prosjekt.
