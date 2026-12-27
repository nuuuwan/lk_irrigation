# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--28_01:02:56-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **354,407 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **15** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-28 01:02:56 | Thawalama (Gin Ganga) | 2.26 | 🟢 Normal | -0.152 |  |
| 2026-12-28 01:02:42 | Siyambalanduwa (Heda Oya) | 1.17 | 🟢 Normal | -0.020 |  |
| 2026-12-28 01:02:35 | Glencourse (Kelani Ganga) | 8.96 | 🟢 Normal | 0.089 | 🔺 Rising |
| 2026-12-28 01:02:32 | Yaka Wewa (Ma Oya) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-28 01:02:16 | Katharagama (Menik Ganga) | 0.21 | 🟢 Normal | 0.000 |  |
| 2026-12-28 01:02:14 | Manampitiya (Mahaweli Ganga) | 2.02 | 🟢 Normal | -0.040 |  |
| 2026-12-28 01:02:05 | Badalgama (Maha Oya) | 2.32 | 🟢 Normal | 0.000 |  |
| 2026-12-28 01:02:02 | Nagalagam Street (Kelani Ganga) | 0.46 | 🟢 Normal | 0.091 | 🔺 Rising |
| 2026-12-28 01:02:01 | Nawalapitiya (Mahaweli Ganga) | 1.02 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-28 01:01:59 | Peradeniya (Mahaweli Ganga) | 2.09 | 🟢 Normal | -0.067 |  |
| 2026-12-28 01:01:16 | Wellawaya (Kirindi Oya) | 1.28 | 🟢 Normal | 0.000 |  |
| 2026-12-28 01:01:16 | Moragaswewa (Deduru Oya) | 1.07 | 🟢 Normal | -0.010 |  |
| 2026-12-28 01:01:13 | Padiyathalawa (Maduru Oya) | 1.17 | 🟢 Normal | 0.000 |  |
| 2026-12-28 01:00:30 | Magura (Kalu Ganga) | 3.34 | 🟢 Normal | 0.293 | 🔺 Rising |
| 2026-12-28 01:00:29 | Moraketiya (Walawe Ganga) | 1.02 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-28 01:00:30 | Magura (Kalu Ganga) | 3.34 | 🟢 Normal | 0.293 | 🔺 Rising |
| 2026-12-28 00:03:08 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.20 | 🟢 Normal | 0.279 | 🔺 Rising |
| 2026-12-28 00:07:23 | Ellagawa (Kalu Ganga) | 5.58 | 🟢 Normal | 0.184 | 🔺 Rising |
| 2026-12-28 00:12:28 | Putupaula (Kalu Ganga) | 0.57 | 🟢 Normal | 0.115 | 🔺 Rising |
| 2026-12-28 00:06:15 | Baddegama (Gin Ganga) | 1.46 | 🟢 Normal | 0.110 | 🔺 Rising |
| 2026-12-28 01:02:02 | Nagalagam Street (Kelani Ganga) | 0.46 | 🟢 Normal | 0.091 | 🔺 Rising |
| 2026-12-28 01:02:35 | Glencourse (Kelani Ganga) | 8.96 | 🟢 Normal | 0.089 | 🔺 Rising |
| 2026-12-28 01:02:01 | Nawalapitiya (Mahaweli Ganga) | 1.02 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-27 18:00:31 | Thanthirimale (Malwathu Oya) | 1.31 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-28 00:02:38 | Kithulgala (Kelani Ganga) | 1.68 | 🟢 Normal | 0.000 |  |
| 2026-12-27 18:02:35 | Weraganthota (Mahaweli Ganga) | -1.18 | 🟢 Normal | 0.000 |  |
| 2026-12-28 01:01:16 | Wellawaya (Kirindi Oya) | 1.28 | 🟢 Normal | 0.000 |  |
| 2026-12-28 00:06:53 | Nakkala (Kumbukkan Oya) | 1.33 | 🟢 Normal | 0.000 |  |
| 2026-12-28 01:02:32 | Yaka Wewa (Ma Oya) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-28 00:01:31 | Giriulla (Maha Oya) | 1.17 | 🟢 Normal | 0.000 |  |
| 2026-12-28 00:08:46 | Horowpothana (Yan Oya) | 2.15 | 🟢 Normal | 0.000 |  |
| 2026-12-27 18:01:45 | Galgamuwa (Mee Oya) | 0.23 | 🟢 Normal | 0.000 |  |
| 2026-12-27 23:21:48 | Pitabeddara (Nilwala Ganga) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-28 01:01:13 | Padiyathalawa (Maduru Oya) | 1.17 | 🟢 Normal | 0.000 |  |
| 2026-12-28 01:00:29 | Moraketiya (Walawe Ganga) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-28 00:06:56 | Thaldena (Mahaweli Ganga) | 0.81 | 🟢 Normal | 0.000 |  |
| 2026-12-28 01:02:16 | Katharagama (Menik Ganga) | 0.21 | 🟢 Normal | 0.000 |  |
| 2026-12-28 01:02:05 | Badalgama (Maha Oya) | 2.32 | 🟢 Normal | 0.000 |  |
| 2026-12-28 00:02:22 | Holombuwa (Kelani Ganga) | 0.46 | 🟢 Normal | 0.000 |  |
| 2026-12-28 00:11:26 | Urawa (Nilwala Ganga) | 0.73 | 🟢 Normal | 0.000 |  |
| 2026-12-28 00:06:36 | Thanamalwila (Kirindi Oya) | 1.31 | 🟢 Normal | 0.000 |  |
| 2026-12-27 23:12:07 | Norwood (Kelani Ganga) | 0.85 | 🟢 Normal | -0.009 |  |
| 2026-12-28 00:06:55 | Kuda Oya (Kirindi Oya) | 1.39 | 🟢 Normal | -0.009 |  |
| 2026-12-28 01:01:16 | Moragaswewa (Deduru Oya) | 1.07 | 🟢 Normal | -0.010 |  |
| 2026-12-28 00:03:14 | Dunamale (Aththanagalu Oya) | 1.07 | 🟢 Normal | -0.010 |  |
| 2026-12-28 00:10:30 | Panadugama (Nilwala Ganga) | 3.14 | 🟢 Normal | -0.018 |  |
| 2026-12-28 01:02:42 | Siyambalanduwa (Heda Oya) | 1.17 | 🟢 Normal | -0.020 |  |
| 2026-12-28 00:01:48 | Thalgahagoda (Nilwala Ganga) | 0.56 | 🟢 Normal | -0.021 |  |
| 2026-12-28 00:06:56 | Hanwella (Kelani Ganga) | 0.68 | 🟢 Normal | -0.040 |  |
| 2026-12-28 01:02:14 | Manampitiya (Mahaweli Ganga) | 2.02 | 🟢 Normal | -0.040 |  |
| 2026-12-28 00:04:12 | Rathnapura (Kalu Ganga) | 3.41 | 🟢 Normal | -0.049 |  |
| 2026-12-28 01:01:59 | Peradeniya (Mahaweli Ganga) | 2.09 | 🟢 Normal | -0.067 |  |
| 2026-12-28 01:02:56 | Thawalama (Gin Ganga) | 2.26 | 🟢 Normal | -0.152 |  |
| 2026-12-28 00:04:24 | Deraniyagala (Kelani Ganga) | 1.06 | 🟢 Normal | -0.206 |  |

## River Water Level Charts by Station

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)