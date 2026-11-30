# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--11--30_21:02:56-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **330,068 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Thalgahagoda — Alert; 🟡 Panadugama — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **16** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-11-30 21:02:56 | Dunamale (Aththanagalu Oya) | 2.20 | 🟢 Normal | 0.000 |  |
| 2026-11-30 21:02:47 | Nagalagam Street (Kelani Ganga) | 0.52 | 🟢 Normal | -0.075 |  |
| 2026-11-30 21:02:46 | Panadugama (Nilwala Ganga) | 5.22 | 🟡 Alert | -0.051 |  |
| 2026-11-30 21:02:25 | Deraniyagala (Kelani Ganga) | 0.64 | 🟢 Normal | -0.010 |  |
| 2026-11-30 21:02:23 | Ellagawa (Kalu Ganga) | 5.72 | 🟢 Normal | -0.040 |  |
| 2026-11-30 21:02:21 | Badalgama (Maha Oya) | 2.77 | 🟢 Normal | -0.012 |  |
| 2026-11-30 21:02:08 | Glencourse (Kelani Ganga) | 9.80 | 🟢 Normal | 0.041 | 🔺 Rising |
| 2026-11-30 21:02:03 | Yaka Wewa (Ma Oya) | 0.48 | 🟢 Normal | 0.000 |  |
| 2026-11-30 21:01:58 | Magura (Kalu Ganga) | 2.05 | 🟢 Normal | 0.033 | 🔺 Rising |
| 2026-11-30 21:01:57 | Manampitiya (Mahaweli Ganga) | 1.15 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-11-30 21:01:56 | Padiyathalawa (Maduru Oya) | 0.43 | 🟢 Normal | 0.000 |  |
| 2026-11-30 21:01:43 | Kuda Oya (Kirindi Oya) | 1.69 | 🟢 Normal | -0.010 |  |
| 2026-11-30 21:01:27 | Nawalapitiya (Mahaweli Ganga) | 1.18 | 🟢 Normal | 0.000 |  |
| 2026-11-30 21:00:56 | Nakkala (Kumbukkan Oya) | 0.84 | 🟢 Normal | 0.000 |  |
| 2026-11-30 21:00:49 | Horowpothana (Yan Oya) | 1.96 | 🟢 Normal | -0.010 |  |
| 2026-11-30 20:19:47 | Kithulgala (Kelani Ganga) | 1.83 | 🟢 Normal | -0.130 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-11-30 20:11:03 | Thalgahagoda (Nilwala Ganga) | 1.45 | 🟡 Alert | 0.000 |  |
| 2026-11-30 21:02:46 | Panadugama (Nilwala Ganga) | 5.22 | 🟡 Alert | -0.051 |  |
| 2026-11-30 18:00:20 | Weraganthota (Mahaweli Ganga) | -2.35 | 🟢 Normal | 0.136 | 🔺 Rising |
| 2026-11-30 20:03:49 | Thawalama (Gin Ganga) | 2.40 | 🟢 Normal | 0.053 | 🔺 Rising |
| 2026-11-30 21:02:08 | Glencourse (Kelani Ganga) | 9.80 | 🟢 Normal | 0.041 | 🔺 Rising |
| 2026-11-30 21:01:58 | Magura (Kalu Ganga) | 2.05 | 🟢 Normal | 0.033 | 🔺 Rising |
| 2026-11-30 21:01:57 | Manampitiya (Mahaweli Ganga) | 1.15 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-11-30 20:05:28 | Peradeniya (Mahaweli Ganga) | 2.42 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-11-30 20:00:11 | Wellawaya (Kirindi Oya) | 1.18 | 🟢 Normal | 0.000 |  |
| 2026-11-30 21:00:56 | Nakkala (Kumbukkan Oya) | 0.84 | 🟢 Normal | 0.000 |  |
| 2026-11-30 20:06:24 | Moragaswewa (Deduru Oya) | 1.11 | 🟢 Normal | 0.000 |  |
| 2026-11-30 21:01:27 | Nawalapitiya (Mahaweli Ganga) | 1.18 | 🟢 Normal | 0.000 |  |
| 2026-11-30 21:02:03 | Yaka Wewa (Ma Oya) | 0.48 | 🟢 Normal | 0.000 |  |
| 2026-11-30 18:06:15 | Galgamuwa (Mee Oya) | 0.17 | 🟢 Normal | 0.000 |  |
| 2026-11-30 20:15:03 | Norwood (Kelani Ganga) | 0.81 | 🟢 Normal | 0.000 |  |
| 2026-11-30 21:01:56 | Padiyathalawa (Maduru Oya) | 0.43 | 🟢 Normal | 0.000 |  |
| 2026-11-30 20:05:41 | Moraketiya (Walawe Ganga) | 1.72 | 🟢 Normal | 0.000 |  |
| 2026-11-30 20:03:11 | Siyambalanduwa (Heda Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-11-30 21:02:56 | Dunamale (Aththanagalu Oya) | 2.20 | 🟢 Normal | 0.000 |  |
| 2026-11-30 20:02:39 | Katharagama (Menik Ganga) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-11-30 20:08:10 | Putupaula (Kalu Ganga) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-11-30 20:05:36 | Holombuwa (Kelani Ganga) | 0.75 | 🟢 Normal | 0.000 |  |
| 2026-11-30 20:05:32 | Rathnapura (Kalu Ganga) | 2.05 | 🟢 Normal | 0.000 |  |
| 2026-11-30 20:08:28 | Baddegama (Gin Ganga) | 1.87 | 🟢 Normal | -0.010 |  |
| 2026-11-30 21:00:49 | Horowpothana (Yan Oya) | 1.96 | 🟢 Normal | -0.010 |  |
| 2026-11-30 21:01:43 | Kuda Oya (Kirindi Oya) | 1.69 | 🟢 Normal | -0.010 |  |
| 2026-11-30 21:02:25 | Deraniyagala (Kelani Ganga) | 0.64 | 🟢 Normal | -0.010 |  |
| 2026-11-30 18:00:44 | Thanthirimale (Malwathu Oya) | 1.21 | 🟢 Normal | -0.010 |  |
| 2026-11-30 21:02:21 | Badalgama (Maha Oya) | 2.77 | 🟢 Normal | -0.012 |  |
| 2026-11-30 20:06:35 | Giriulla (Maha Oya) | 1.49 | 🟢 Normal | -0.013 |  |
| 2026-11-30 20:05:04 | Thaldena (Mahaweli Ganga) | 0.45 | 🟢 Normal | -0.013 |  |
| 2026-11-30 20:02:46 | Thanamalwila (Kirindi Oya) | 1.36 | 🟢 Normal | -0.020 |  |
| 2026-11-30 20:03:58 | Urawa (Nilwala Ganga) | 1.03 | 🟢 Normal | -0.020 |  |
| 2026-11-30 19:07:13 | Pitabeddara (Nilwala Ganga) | 1.51 | 🟢 Normal | -0.027 |  |
| 2026-11-30 20:05:11 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.53 | 🟢 Normal | -0.028 |  |
| 2026-11-30 20:06:27 | Hanwella (Kelani Ganga) | 1.70 | 🟢 Normal | -0.040 |  |
| 2026-11-30 21:02:23 | Ellagawa (Kalu Ganga) | 5.72 | 🟢 Normal | -0.040 |  |
| 2026-11-30 21:02:47 | Nagalagam Street (Kelani Ganga) | 0.52 | 🟢 Normal | -0.075 |  |
| 2026-11-30 20:19:47 | Kithulgala (Kelani Ganga) | 1.83 | 🟢 Normal | -0.130 |  |

## River Water Level Charts by Station

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)