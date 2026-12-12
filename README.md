# Fresnel Core

Planleggingsverktøy for **MeshCore-nett i Norge**. Du tegner i kartet og ser om linkene holder, hvor nodene når ut og hvor neste repeater bør stå. Terrenget kommer fra Kartverket.

**Nettside:** [www.meshcore.no](https://www.meshcore.no)

## Last ned

Siste versjon ligger under **[Releases](../../releases/latest)**.

| Plattform | Fil |
|---|---|
| Windows 10/11 (x64) | `Fresnel-Core-Setup-x.y.z.exe` |
| macOS (Apple Silicon og Intel) | `Fresnel-Core-x.y.z.dmg` |
| Raspberry Pi 4/5 og Linux (arm64) | `Fresnel-Core-x.y.z-arm64.AppImage` |
| Docker (nettleser, Pi eller PC) | se under |

### Docker

```bash
docker run -d -p 8080:80 --name fresnel-core ghcr.io/meshcore-no/fresnel-core:latest
```

Åpne deretter `http://<maskinen>:8080` i nettleseren. Imaget finnes for både arm64 (Raspberry Pi) og amd64 (PC).

## Hva den gjør

- **Radiolinker:** terrengprofil med Fresnel-sone, linkbudsjett, skog og årstid, refleksjon fra vann og linker med flere hopp.
- **Høyde som trengs:** hvor mye en mast må heves for fri sikt.
- **Finn rute automatisk:** en kjede av repeatere mellom to punkter, helst via plasser som allerede har utstyr og strøm.
- **Dekningskart:** signal i dBm, margin eller «når / når ikke». Rundstrålende antenne eller retningsantenne.
- **Utvid nettet:** forslag til beste plass for neste repeater.
- **Sikt:** hva ser jeg herfra, med 3D-panorama.
- **MeshCore-profiler:** ferdige radio- og enhetsprofiler, med varsel om EU-grenser for effekt.
- **Felles nett:** en delt oversikt over faste repeatere og romservere, som også virker uten dekning.
- **Deling:** PDF-rapport og del-lenke for en link.

## Felles nett

Faste MeshCore-repeatere og romservere i Norge samles i én åpen fil: [meshcore-no/fresnel-core-nett](https://github.com/meshcore-no/fresnel-core-nett). Der kan du også [melde inn en node](https://github.com/meshcore-no/fresnel-core-nett/issues/new?template=ny-node.yml).

## Tilbakemeldinger

Feil og ønsker tas imot under [Issues](../../issues).

---

Terreng og stedsnavn © Kartverket (CC BY 4.0). Kart © OpenStreetMap-bidragsytere. Dette er et norsk fellesskapsprosjekt og ikke et offisielt MeshCore-prosjekt.
