# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--05_10:03:03-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **334,109 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Kalawellawa (Millakanda) — Alert; 🟡 Thalgahagoda — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **17** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-05 10:03:03 | Nawalapitiya (Mahaweli Ganga) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-05 10:03:02 | Thanamalwila (Kirindi Oya) | 1.15 | 🟢 Normal | -0.021 |  |
| 2026-12-05 10:02:55 | Hanwella (Kelani Ganga) | 1.84 | 🟢 Normal | -0.040 |  |
| 2026-12-05 10:02:37 | Nakkala (Kumbukkan Oya) | 1.43 | 🟢 Normal | -0.010 |  |
| 2026-12-05 10:02:28 | Yaka Wewa (Ma Oya) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-05 10:02:25 | Dunamale (Aththanagalu Oya) | 2.12 | 🟢 Normal | 0.000 |  |
| 2026-12-05 10:02:23 | Kalawellawa (Millakanda) (Kalu Ganga) | 5.10 | 🟡 Alert | 0.000 |  |
| 2026-12-05 10:02:13 | Ellagawa (Kalu Ganga) | 5.52 | 🟢 Normal | -0.033 |  |
| 2026-12-05 10:02:11 | Manampitiya (Mahaweli Ganga) | 2.28 | 🟢 Normal | 0.079 | 🔺 Rising |
| 2026-12-05 10:01:54 | Peradeniya (Mahaweli Ganga) | 2.58 | 🟢 Normal | 0.208 | 🔺 Rising |
| 2026-12-05 10:01:35 | Galgamuwa (Mee Oya) | 0.48 | 🟢 Normal | -0.011 |  |
| 2026-12-05 10:01:29 | Weraganthota (Mahaweli Ganga) | -0.76 | 🟢 Normal | 0.126 | 🔺 Rising |
| 2026-12-05 10:01:18 | Siyambalanduwa (Heda Oya) | 1.03 | 🟢 Normal | -0.039 |  |
| 2026-12-05 10:01:15 | Wellawaya (Kirindi Oya) | 1.13 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-05 10:01:13 | Padiyathalawa (Maduru Oya) | 1.80 | 🟢 Normal | 0.000 |  |
| 2026-12-05 10:00:55 | Thalgahagoda (Nilwala Ganga) | 1.51 | 🟡 Alert | -0.052 |  |
| 2026-12-05 10:00:33 | Thanthirimale (Malwathu Oya) | 1.82 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-05 10:02:23 | Kalawellawa (Millakanda) (Kalu Ganga) | 5.10 | 🟡 Alert | 0.000 |  |
| 2026-12-05 10:00:55 | Thalgahagoda (Nilwala Ganga) | 1.51 | 🟡 Alert | -0.052 |  |
| 2026-12-05 10:01:54 | Peradeniya (Mahaweli Ganga) | 2.58 | 🟢 Normal | 0.208 | 🔺 Rising |
| 2026-12-05 10:01:29 | Weraganthota (Mahaweli Ganga) | -0.76 | 🟢 Normal | 0.126 | 🔺 Rising |
| 2026-12-05 10:02:11 | Manampitiya (Mahaweli Ganga) | 2.28 | 🟢 Normal | 0.079 | 🔺 Rising |
| 2026-12-05 09:05:01 | Nagalagam Street (Kelani Ganga) | 0.55 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-05 10:01:15 | Wellawaya (Kirindi Oya) | 1.13 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-05 09:02:48 | Holombuwa (Kelani Ganga) | 0.72 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-05 09:05:17 | Badalgama (Maha Oya) | 2.79 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-05 09:08:01 | Moragaswewa (Deduru Oya) | 2.41 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-05 09:02:37 | Kithulgala (Kelani Ganga) | 1.60 | 🟢 Normal | 0.000 |  |
| 2026-12-05 10:03:03 | Nawalapitiya (Mahaweli Ganga) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-05 10:02:28 | Yaka Wewa (Ma Oya) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-05 09:09:04 | Magura (Kalu Ganga) | 3.68 | 🟢 Normal | 0.000 |  |
| 2026-12-05 09:11:29 | Norwood (Kelani Ganga) | 0.79 | 🟢 Normal | 0.000 |  |
| 2026-12-05 09:04:05 | Deraniyagala (Kelani Ganga) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-05 10:01:13 | Padiyathalawa (Maduru Oya) | 1.80 | 🟢 Normal | 0.000 |  |
| 2026-12-05 09:07:47 | Glencourse (Kelani Ganga) | 9.86 | 🟢 Normal | 0.000 |  |
| 2026-12-05 09:02:56 | Moraketiya (Walawe Ganga) | 1.72 | 🟢 Normal | 0.000 |  |
| 2026-12-05 10:02:25 | Dunamale (Aththanagalu Oya) | 2.12 | 🟢 Normal | 0.000 |  |
| 2026-12-05 09:05:48 | Thaldena (Mahaweli Ganga) | 0.85 | 🟢 Normal | 0.000 |  |
| 2026-12-05 09:02:46 | Katharagama (Menik Ganga) | -0.05 | 🟢 Normal | 0.000 |  |
| 2026-12-05 09:03:49 | Putupaula (Kalu Ganga) | 1.18 | 🟢 Normal | 0.000 |  |
| 2026-12-05 10:00:33 | Thanthirimale (Malwathu Oya) | 1.82 | 🟢 Normal | 0.000 |  |
| 2026-12-05 09:08:12 | Urawa (Nilwala Ganga) | 0.88 | 🟢 Normal | 0.000 |  |
| 2026-12-05 09:06:36 | Baddegama (Gin Ganga) | 2.80 | 🟢 Normal | -0.010 |  |
| 2026-12-05 10:02:37 | Nakkala (Kumbukkan Oya) | 1.43 | 🟢 Normal | -0.010 |  |
| 2026-12-05 09:00:24 | Kuda Oya (Kirindi Oya) | 1.57 | 🟢 Normal | -0.011 |  |
| 2026-12-05 10:01:35 | Galgamuwa (Mee Oya) | 0.48 | 🟢 Normal | -0.011 |  |
| 2026-12-05 09:05:33 | Pitabeddara (Nilwala Ganga) | 1.52 | 🟢 Normal | -0.019 |  |
| 2026-12-05 09:02:56 | Giriulla (Maha Oya) | 1.52 | 🟢 Normal | -0.020 |  |
| 2026-12-05 10:03:02 | Thanamalwila (Kirindi Oya) | 1.15 | 🟢 Normal | -0.021 |  |
| 2026-12-05 09:04:05 | Horowpothana (Yan Oya) | 3.22 | 🟢 Normal | -0.029 |  |
| 2026-12-05 10:02:13 | Ellagawa (Kalu Ganga) | 5.52 | 🟢 Normal | -0.033 |  |
| 2026-12-05 09:01:46 | Rathnapura (Kalu Ganga) | 1.70 | 🟢 Normal | -0.037 |  |
| 2026-12-05 10:01:18 | Siyambalanduwa (Heda Oya) | 1.03 | 🟢 Normal | -0.039 |  |
| 2026-12-05 10:02:55 | Hanwella (Kelani Ganga) | 1.84 | 🟢 Normal | -0.040 |  |
| 2026-12-05 09:02:34 | Panadugama (Nilwala Ganga) | 4.84 | 🟢 Normal | -0.074 |  |
| 2026-12-05 09:02:16 | Thawalama (Gin Ganga) | 2.30 | 🟢 Normal | -0.317 |  |

## River Water Level Charts by Station

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)