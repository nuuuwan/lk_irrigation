# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--05_15:03:16-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **334,304 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Thalgahagoda — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **18** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-05 15:03:16 | Panadugama (Nilwala Ganga) | 4.58 | 🟢 Normal | -0.040 |  |
| 2026-12-05 15:02:33 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.97 | 🟢 Normal | -0.031 |  |
| 2026-12-05 15:02:32 | Kithulgala (Kelani Ganga) | 1.75 | 🟢 Normal | 0.000 |  |
| 2026-12-05 15:02:17 | Giriulla (Maha Oya) | 1.53 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-05 15:02:11 | Ellagawa (Kalu Ganga) | 5.34 | 🟢 Normal | -0.041 |  |
| 2026-12-05 15:01:59 | Hanwella (Kelani Ganga) | 1.79 | 🟢 Normal | 0.000 |  |
| 2026-12-05 15:01:46 | Horowpothana (Yan Oya) | 3.11 | 🟢 Normal | 0.000 |  |
| 2026-12-05 15:01:43 | Wellawaya (Kirindi Oya) | 1.19 | 🟢 Normal | 0.050 | 🔺 Rising |
| 2026-12-05 15:01:33 | Nawalapitiya (Mahaweli Ganga) | 1.15 | 🟢 Normal | -0.010 |  |
| 2026-12-05 15:01:28 | Yaka Wewa (Ma Oya) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-05 15:01:21 | Kuda Oya (Kirindi Oya) | 1.54 | 🟢 Normal | -0.010 |  |
| 2026-12-05 15:01:17 | Thanthirimale (Malwathu Oya) | 1.72 | 🟢 Normal | 0.000 |  |
| 2026-12-05 15:01:17 | Weraganthota (Mahaweli Ganga) | -0.97 | 🟢 Normal | -0.152 |  |
| 2026-12-05 15:01:10 | Manampitiya (Mahaweli Ganga) | 2.78 | 🟢 Normal | 0.097 | 🔺 Rising |
| 2026-12-05 15:01:02 | Nakkala (Kumbukkan Oya) | 1.71 | 🟢 Normal | 0.061 | 🔺 Rising |
| 2026-12-05 15:00:55 | Siyambalanduwa (Heda Oya) | 0.99 | 🟢 Normal | -0.010 |  |
| 2026-12-05 14:27:50 | Urawa (Nilwala Ganga) | 0.88 | 🟢 Normal | 0.000 |  |
| 2026-12-05 14:26:06 | Thalgahagoda (Nilwala Ganga) | 1.52 | 🟡 Alert | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-05 14:26:06 | Thalgahagoda (Nilwala Ganga) | 1.52 | 🟡 Alert | 0.000 |  |
| 2026-12-05 15:01:10 | Manampitiya (Mahaweli Ganga) | 2.78 | 🟢 Normal | 0.097 | 🔺 Rising |
| 2026-12-05 15:01:02 | Nakkala (Kumbukkan Oya) | 1.71 | 🟢 Normal | 0.061 | 🔺 Rising |
| 2026-12-05 15:01:43 | Wellawaya (Kirindi Oya) | 1.19 | 🟢 Normal | 0.050 | 🔺 Rising |
| 2026-12-05 14:02:37 | Deraniyagala (Kelani Ganga) | 0.57 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-05 14:08:46 | Holombuwa (Kelani Ganga) | 0.82 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-05 14:03:25 | Putupaula (Kalu Ganga) | 1.22 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-05 15:02:17 | Giriulla (Maha Oya) | 1.53 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-05 15:02:32 | Kithulgala (Kelani Ganga) | 1.75 | 🟢 Normal | 0.000 |  |
| 2026-12-05 15:01:28 | Yaka Wewa (Ma Oya) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-05 15:01:46 | Horowpothana (Yan Oya) | 3.11 | 🟢 Normal | 0.000 |  |
| 2026-12-05 13:03:50 | Galgamuwa (Mee Oya) | 0.49 | 🟢 Normal | 0.000 |  |
| 2026-12-05 14:02:35 | Pitabeddara (Nilwala Ganga) | 1.44 | 🟢 Normal | 0.000 |  |
| 2026-12-05 14:06:07 | Norwood (Kelani Ganga) | 0.79 | 🟢 Normal | 0.000 |  |
| 2026-12-05 15:01:59 | Hanwella (Kelani Ganga) | 1.79 | 🟢 Normal | 0.000 |  |
| 2026-12-05 14:08:39 | Moraketiya (Walawe Ganga) | 1.72 | 🟢 Normal | 0.000 |  |
| 2026-12-05 14:02:58 | Katharagama (Menik Ganga) | -0.04 | 🟢 Normal | 0.000 |  |
| 2026-12-05 15:01:17 | Thanthirimale (Malwathu Oya) | 1.72 | 🟢 Normal | 0.000 |  |
| 2026-12-05 14:27:50 | Urawa (Nilwala Ganga) | 0.88 | 🟢 Normal | 0.000 |  |
| 2026-12-05 15:01:21 | Kuda Oya (Kirindi Oya) | 1.54 | 🟢 Normal | -0.010 |  |
| 2026-12-05 14:05:53 | Badalgama (Maha Oya) | 2.75 | 🟢 Normal | -0.010 |  |
| 2026-12-05 14:01:20 | Thanamalwila (Kirindi Oya) | 1.09 | 🟢 Normal | -0.010 |  |
| 2026-12-05 15:00:55 | Siyambalanduwa (Heda Oya) | 0.99 | 🟢 Normal | -0.010 |  |
| 2026-12-05 14:03:09 | Moragaswewa (Deduru Oya) | 2.44 | 🟢 Normal | -0.010 |  |
| 2026-12-05 15:01:33 | Nawalapitiya (Mahaweli Ganga) | 1.15 | 🟢 Normal | -0.010 |  |
| 2026-12-05 14:10:49 | Padiyathalawa (Maduru Oya) | 1.58 | 🟢 Normal | -0.018 |  |
| 2026-12-05 14:05:22 | Thawalama (Gin Ganga) | 2.21 | 🟢 Normal | -0.019 |  |
| 2026-12-05 14:05:34 | Thaldena (Mahaweli Ganga) | 1.10 | 🟢 Normal | -0.019 |  |
| 2026-12-05 14:15:38 | Baddegama (Gin Ganga) | 2.68 | 🟢 Normal | -0.019 |  |
| 2026-12-05 14:11:10 | Rathnapura (Kalu Ganga) | 1.52 | 🟢 Normal | -0.020 |  |
| 2026-12-05 14:05:37 | Glencourse (Kelani Ganga) | 9.92 | 🟢 Normal | -0.029 |  |
| 2026-12-05 15:02:33 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.97 | 🟢 Normal | -0.031 |  |
| 2026-12-05 14:05:34 | Peradeniya (Mahaweli Ganga) | 2.60 | 🟢 Normal | -0.033 |  |
| 2026-12-05 15:03:16 | Panadugama (Nilwala Ganga) | 4.58 | 🟢 Normal | -0.040 |  |
| 2026-12-05 15:02:11 | Ellagawa (Kalu Ganga) | 5.34 | 🟢 Normal | -0.041 |  |
| 2026-12-05 14:01:18 | Dunamale (Aththanagalu Oya) | 2.00 | 🟢 Normal | -0.049 |  |
| 2026-12-05 14:05:50 | Nagalagam Street (Kelani Ganga) | 0.50 | 🟢 Normal | -0.059 |  |
| 2026-12-05 15:01:17 | Weraganthota (Mahaweli Ganga) | -0.97 | 🟢 Normal | -0.152 |  |
| 2026-12-05 14:03:51 | Magura (Kalu Ganga) | 2.96 | 🟢 Normal | -0.167 |  |

## River Water Level Charts by Station

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)