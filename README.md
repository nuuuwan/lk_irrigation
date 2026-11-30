# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--11--30_06:14:17-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **329,509 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Kalawellawa (Millakanda) — Alert; 🟡 Thalgahagoda — Alert; 🟡 Panadugama — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **37** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-11-30 06:14:17 | Ellagawa (Kalu Ganga) | 6.30 | 🟢 Normal | 0.058 | 🔺 Rising |
| 2026-11-30 06:12:26 | Baddegama (Gin Ganga) | 2.18 | 🟢 Normal | 0.000 |  |
| 2026-11-30 06:12:08 | Baddegama (Gin Ganga) | 2.18 | 🟢 Normal | 0.000 |  |
| 2026-11-30 06:07:23 | Thalgahagoda (Nilwala Ganga) | 1.46 | 🟡 Alert | 0.009 | 🔺 Rising |
| 2026-11-30 06:07:19 | Holombuwa (Kelani Ganga) | 0.86 | 🟢 Normal | 0.000 |  |
| 2026-11-30 06:07:14 | Katharagama (Menik Ganga) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-11-30 06:06:57 | Magura (Kalu Ganga) | 2.45 | 🟢 Normal | -0.106 |  |
| 2026-11-30 06:06:56 | Urawa (Nilwala Ganga) | 1.27 | 🟢 Normal | -0.029 |  |
| 2026-11-30 06:06:07 | Glencourse (Kelani Ganga) | 10.20 | 🟢 Normal | 0.000 |  |
| 2026-11-30 06:06:07 | Norwood (Kelani Ganga) | 0.85 | 🟢 Normal | 0.000 |  |
| 2026-11-30 06:04:49 | Deraniyagala (Kelani Ganga) | 0.65 | 🟢 Normal | -0.090 |  |
| 2026-11-30 06:04:46 | Wellawaya (Kirindi Oya) | 1.35 | 🟢 Normal | -0.021 |  |
| 2026-11-30 06:04:36 | Padiyathalawa (Maduru Oya) | 0.45 | 🟢 Normal | 0.000 |  |
| 2026-11-30 06:04:10 | Kalawellawa (Millakanda) (Kalu Ganga) | 5.34 | 🟡 Alert | 0.518 | 🔺 Rising |
| 2026-11-30 06:04:08 | Thanamalwila (Kirindi Oya) | 1.52 | 🟢 Normal | -0.019 |  |
| 2026-11-30 06:03:56 | Yaka Wewa (Ma Oya) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-11-30 06:03:44 | Peradeniya (Mahaweli Ganga) | 2.51 | 🟢 Normal | -0.088 |  |
| 2026-11-30 06:03:33 | Thaldena (Mahaweli Ganga) | 0.48 | 🟢 Normal | 0.000 |  |
| 2026-11-30 06:03:26 | Horowpothana (Yan Oya) | 2.13 | 🟢 Normal | 0.000 |  |
| 2026-11-30 06:02:46 | Panadugama (Nilwala Ganga) | 5.99 | 🟡 Alert | -0.040 |  |
| 2026-11-30 06:02:41 | Moraketiya (Walawe Ganga) | 1.76 | 🟢 Normal | -0.042 |  |
| 2026-11-30 06:02:29 | Siyambalanduwa (Heda Oya) | 0.65 | 🟢 Normal | 0.000 |  |
| 2026-11-30 06:02:26 | Moragaswewa (Deduru Oya) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-11-30 06:02:23 | Badalgama (Maha Oya) | 2.89 | 🟢 Normal | -0.020 |  |
| 2026-11-30 06:02:19 | Nagalagam Street (Kelani Ganga) | 0.67 | 🟢 Normal | 0.000 |  |
| 2026-11-30 06:02:19 | Putupaula (Kalu Ganga) | 1.25 | 🟢 Normal | -0.031 |  |
| 2026-11-30 06:02:10 | Hanwella (Kelani Ganga) | 2.05 | 🟢 Normal | 0.000 |  |
| 2026-11-30 06:02:07 | Kuda Oya (Kirindi Oya) | 1.78 | 🟢 Normal | -0.010 |  |
| 2026-11-30 06:02:03 | Rathnapura (Kalu Ganga) | 2.95 | 🟢 Normal | -0.120 |  |
| 2026-11-30 06:01:43 | Nawalapitiya (Mahaweli Ganga) | 1.19 | 🟢 Normal | -0.013 |  |
| 2026-11-30 06:01:28 | Weraganthota (Mahaweli Ganga) | -2.05 | 🟢 Normal | 0.067 | 🔺 Rising |
| 2026-11-30 06:01:15 | Giriulla (Maha Oya) | 1.57 | 🟢 Normal | -0.010 |  |
| 2026-11-30 06:01:02 | Pitabeddara (Nilwala Ganga) | 2.65 | 🟢 Normal | -0.242 |  |
| 2026-11-30 06:01:02 | Kithulgala (Kelani Ganga) | 1.80 | 🟢 Normal | 0.425 | 🔺 Rising |
| 2026-11-30 06:00:41 | Manampitiya (Mahaweli Ganga) | 1.05 | 🟢 Normal | -2.293 |  |
| 2026-11-30 06:00:30 | Thawalama (Gin Ganga) | 2.26 | 🟢 Normal | -0.071 |  |
| 2026-11-30 05:55:27 | Manampitiya (Mahaweli Ganga) | 1.25 | 🟢 Normal | -2.293 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-11-30 06:04:10 | Kalawellawa (Millakanda) (Kalu Ganga) | 5.34 | 🟡 Alert | 0.518 | 🔺 Rising |
| 2026-11-30 06:07:23 | Thalgahagoda (Nilwala Ganga) | 1.46 | 🟡 Alert | 0.009 | 🔺 Rising |
| 2026-11-30 06:02:46 | Panadugama (Nilwala Ganga) | 5.99 | 🟡 Alert | -0.040 |  |
| 2026-11-30 06:01:02 | Kithulgala (Kelani Ganga) | 1.80 | 🟢 Normal | 0.425 | 🔺 Rising |
| 2026-11-30 06:01:28 | Weraganthota (Mahaweli Ganga) | -2.05 | 🟢 Normal | 0.067 | 🔺 Rising |
| 2026-11-30 06:14:17 | Ellagawa (Kalu Ganga) | 6.30 | 🟢 Normal | 0.058 | 🔺 Rising |
| 2026-11-30 05:00:32 | Nakkala (Kumbukkan Oya) | 0.85 | 🟢 Normal | 0.000 |  |
| 2026-11-30 06:02:26 | Moragaswewa (Deduru Oya) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-11-30 06:03:56 | Yaka Wewa (Ma Oya) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-11-30 06:03:26 | Horowpothana (Yan Oya) | 2.13 | 🟢 Normal | 0.000 |  |
| 2026-11-30 06:06:07 | Norwood (Kelani Ganga) | 0.85 | 🟢 Normal | 0.000 |  |
| 2026-11-30 06:02:10 | Hanwella (Kelani Ganga) | 2.05 | 🟢 Normal | 0.000 |  |
| 2026-11-30 06:12:26 | Baddegama (Gin Ganga) | 2.18 | 🟢 Normal | 0.000 |  |
| 2026-11-30 06:04:36 | Padiyathalawa (Maduru Oya) | 0.45 | 🟢 Normal | 0.000 |  |
| 2026-11-30 06:02:19 | Nagalagam Street (Kelani Ganga) | 0.67 | 🟢 Normal | 0.000 |  |
| 2026-11-30 06:06:07 | Glencourse (Kelani Ganga) | 10.20 | 🟢 Normal | 0.000 |  |
| 2026-11-30 06:02:29 | Siyambalanduwa (Heda Oya) | 0.65 | 🟢 Normal | 0.000 |  |
| 2026-11-30 06:03:33 | Thaldena (Mahaweli Ganga) | 0.48 | 🟢 Normal | 0.000 |  |
| 2026-11-30 06:07:14 | Katharagama (Menik Ganga) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-11-30 06:07:19 | Holombuwa (Kelani Ganga) | 0.86 | 🟢 Normal | 0.000 |  |
| 2026-11-30 06:02:07 | Kuda Oya (Kirindi Oya) | 1.78 | 🟢 Normal | -0.010 |  |
| 2026-11-30 06:01:15 | Giriulla (Maha Oya) | 1.57 | 🟢 Normal | -0.010 |  |
| 2026-11-29 18:00:42 | Thanthirimale (Malwathu Oya) | 1.32 | 🟢 Normal | -0.010 |  |
| 2026-11-29 18:03:03 | Galgamuwa (Mee Oya) | 0.21 | 🟢 Normal | -0.011 |  |
| 2026-11-30 06:01:43 | Nawalapitiya (Mahaweli Ganga) | 1.19 | 🟢 Normal | -0.013 |  |
| 2026-11-30 06:04:08 | Thanamalwila (Kirindi Oya) | 1.52 | 🟢 Normal | -0.019 |  |
| 2026-11-30 06:02:23 | Badalgama (Maha Oya) | 2.89 | 🟢 Normal | -0.020 |  |
| 2026-11-30 06:04:46 | Wellawaya (Kirindi Oya) | 1.35 | 🟢 Normal | -0.021 |  |
| 2026-11-30 06:06:56 | Urawa (Nilwala Ganga) | 1.27 | 🟢 Normal | -0.029 |  |
| 2026-11-30 06:02:19 | Putupaula (Kalu Ganga) | 1.25 | 🟢 Normal | -0.031 |  |
| 2026-11-30 06:02:41 | Moraketiya (Walawe Ganga) | 1.76 | 🟢 Normal | -0.042 |  |
| 2026-11-30 05:03:11 | Dunamale (Aththanagalu Oya) | 2.48 | 🟢 Normal | -0.059 |  |
| 2026-11-30 06:00:30 | Thawalama (Gin Ganga) | 2.26 | 🟢 Normal | -0.071 |  |
| 2026-11-30 06:03:44 | Peradeniya (Mahaweli Ganga) | 2.51 | 🟢 Normal | -0.088 |  |
| 2026-11-30 06:04:49 | Deraniyagala (Kelani Ganga) | 0.65 | 🟢 Normal | -0.090 |  |
| 2026-11-30 06:06:57 | Magura (Kalu Ganga) | 2.45 | 🟢 Normal | -0.106 |  |
| 2026-11-30 06:02:03 | Rathnapura (Kalu Ganga) | 2.95 | 🟢 Normal | -0.120 |  |
| 2026-11-30 06:01:02 | Pitabeddara (Nilwala Ganga) | 2.65 | 🟢 Normal | -0.242 |  |
| 2026-11-30 06:00:41 | Manampitiya (Mahaweli Ganga) | 1.05 | 🟢 Normal | -2.293 |  |

## River Water Level Charts by Station

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)