# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--05_17:14:08-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **334,407 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Thalgahagoda — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **39** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-05 17:14:08 | Urawa (Nilwala Ganga) | 1.62 | 🟢 Normal | 0.217 | 🔺 Rising |
| 2026-12-05 17:13:46 | Baddegama (Gin Ganga) | 2.56 | 🟢 Normal | -0.018 |  |
| 2026-12-05 17:09:53 | Magura (Kalu Ganga) | 2.69 | 🟢 Normal | -0.108 |  |
| 2026-12-05 17:09:41 | Moraketiya (Walawe Ganga) | 1.77 | 🟢 Normal | 0.069 | 🔺 Rising |
| 2026-12-05 17:08:52 | Katharagama (Menik Ganga) | -0.05 | 🟢 Normal | -0.009 |  |
| 2026-12-05 17:08:41 | Thaldena (Mahaweli Ganga) | 0.96 | 🟢 Normal | -0.046 |  |
| 2026-12-05 17:08:34 | Dunamale (Aththanagalu Oya) | 1.96 | 🟢 Normal | 0.000 |  |
| 2026-12-05 17:08:17 | Badalgama (Maha Oya) | 2.75 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-05 17:07:44 | Pitabeddara (Nilwala Ganga) | 1.98 | 🟢 Normal | 0.060 | 🔺 Rising |
| 2026-12-05 17:07:32 | Thawalama (Gin Ganga) | 2.28 | 🟢 Normal | 0.088 | 🔺 Rising |
| 2026-12-05 17:07:17 | Ellagawa (Kalu Ganga) | 5.28 | 🟢 Normal | -0.018 |  |
| 2026-12-05 17:06:53 | Rathnapura (Kalu Ganga) | 1.57 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-05 17:06:24 | Nagalagam Street (Kelani Ganga) | 0.34 | 🟢 Normal | -0.059 |  |
| 2026-12-05 17:05:54 | Putupaula (Kalu Ganga) | 1.18 | 🟢 Normal | -0.050 |  |
| 2026-12-05 17:05:19 | Norwood (Kelani Ganga) | 0.78 | 🟢 Normal | -0.010 |  |
| 2026-12-05 17:04:48 | Panadugama (Nilwala Ganga) | 4.71 | 🟢 Normal | 0.158 | 🔺 Rising |
| 2026-12-05 17:04:46 | Holombuwa (Kelani Ganga) | 0.86 | 🟢 Normal | -0.010 |  |
| 2026-12-05 17:04:12 | Wellawaya (Kirindi Oya) | 1.19 | 🟢 Normal | -0.040 |  |
| 2026-12-05 17:04:05 | Weraganthota (Mahaweli Ganga) | -1.86 | 🟢 Normal | -0.801 |  |
| 2026-12-05 17:04:02 | Giriulla (Maha Oya) | 1.58 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-05 17:03:55 | Glencourse (Kelani Ganga) | 9.83 | 🟢 Normal | -0.010 |  |
| 2026-12-05 17:03:49 | Peradeniya (Mahaweli Ganga) | 2.76 | 🟢 Normal | 0.064 | 🔺 Rising |
| 2026-12-05 17:03:20 | Galgamuwa (Mee Oya) | 0.51 | 🟢 Normal | 0.000 |  |
| 2026-12-05 17:03:12 | Padiyathalawa (Maduru Oya) | 2.10 | 🟢 Normal | 0.529 | 🔺 Rising |
| 2026-12-05 17:03:06 | Siyambalanduwa (Heda Oya) | 0.99 | 🟢 Normal | 0.000 |  |
| 2026-12-05 17:03:04 | Deraniyagala (Kelani Ganga) | 0.52 | 🟢 Normal | -0.060 |  |
| 2026-12-05 17:02:53 | Manampitiya (Mahaweli Ganga) | 2.95 | 🟢 Normal | 0.083 | 🔺 Rising |
| 2026-12-05 17:02:52 | Kuda Oya (Kirindi Oya) | 1.52 | 🟢 Normal | 0.000 |  |
| 2026-12-05 17:02:50 | Hanwella (Kelani Ganga) | 1.75 | 🟢 Normal | -0.030 |  |
| 2026-12-05 17:02:30 | Nakkala (Kumbukkan Oya) | 1.55 | 🟢 Normal | -0.066 |  |
| 2026-12-05 17:02:19 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.90 | 🟢 Normal | -0.040 |  |
| 2026-12-05 17:01:56 | Thanamalwila (Kirindi Oya) | 1.11 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-05 17:01:48 | Yaka Wewa (Ma Oya) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-05 17:01:38 | Moragaswewa (Deduru Oya) | 2.38 | 🟢 Normal | -0.022 |  |
| 2026-12-05 17:01:24 | Nawalapitiya (Mahaweli Ganga) | 1.14 | 🟢 Normal | -0.010 |  |
| 2026-12-05 17:01:21 | Thalgahagoda (Nilwala Ganga) | 1.51 | 🟡 Alert | 0.000 |  |
| 2026-12-05 17:01:19 | Kithulgala (Kelani Ganga) | 1.79 | 🟢 Normal | 0.060 | 🔺 Rising |
| 2026-12-05 17:01:03 | Horowpothana (Yan Oya) | 3.05 | 🟢 Normal | -0.030 |  |
| 2026-12-05 17:00:59 | Thanthirimale (Malwathu Oya) | 1.73 | 🟢 Normal | 0.010 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-05 17:01:21 | Thalgahagoda (Nilwala Ganga) | 1.51 | 🟡 Alert | 0.000 |  |
| 2026-12-05 17:03:12 | Padiyathalawa (Maduru Oya) | 2.10 | 🟢 Normal | 0.529 | 🔺 Rising |
| 2026-12-05 17:14:08 | Urawa (Nilwala Ganga) | 1.62 | 🟢 Normal | 0.217 | 🔺 Rising |
| 2026-12-05 17:04:48 | Panadugama (Nilwala Ganga) | 4.71 | 🟢 Normal | 0.158 | 🔺 Rising |
| 2026-12-05 17:07:32 | Thawalama (Gin Ganga) | 2.28 | 🟢 Normal | 0.088 | 🔺 Rising |
| 2026-12-05 17:02:53 | Manampitiya (Mahaweli Ganga) | 2.95 | 🟢 Normal | 0.083 | 🔺 Rising |
| 2026-12-05 17:09:41 | Moraketiya (Walawe Ganga) | 1.77 | 🟢 Normal | 0.069 | 🔺 Rising |
| 2026-12-05 17:03:49 | Peradeniya (Mahaweli Ganga) | 2.76 | 🟢 Normal | 0.064 | 🔺 Rising |
| 2026-12-05 17:01:19 | Kithulgala (Kelani Ganga) | 1.79 | 🟢 Normal | 0.060 | 🔺 Rising |
| 2026-12-05 17:07:44 | Pitabeddara (Nilwala Ganga) | 1.98 | 🟢 Normal | 0.060 | 🔺 Rising |
| 2026-12-05 17:04:02 | Giriulla (Maha Oya) | 1.58 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-05 17:06:53 | Rathnapura (Kalu Ganga) | 1.57 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-05 17:08:17 | Badalgama (Maha Oya) | 2.75 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-05 17:00:59 | Thanthirimale (Malwathu Oya) | 1.73 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-05 17:01:56 | Thanamalwila (Kirindi Oya) | 1.11 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-05 17:01:48 | Yaka Wewa (Ma Oya) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-05 17:03:20 | Galgamuwa (Mee Oya) | 0.51 | 🟢 Normal | 0.000 |  |
| 2026-12-05 17:03:06 | Siyambalanduwa (Heda Oya) | 0.99 | 🟢 Normal | 0.000 |  |
| 2026-12-05 17:08:34 | Dunamale (Aththanagalu Oya) | 1.96 | 🟢 Normal | 0.000 |  |
| 2026-12-05 17:02:52 | Kuda Oya (Kirindi Oya) | 1.52 | 🟢 Normal | 0.000 |  |
| 2026-12-05 17:08:52 | Katharagama (Menik Ganga) | -0.05 | 🟢 Normal | -0.009 |  |
| 2026-12-05 17:04:46 | Holombuwa (Kelani Ganga) | 0.86 | 🟢 Normal | -0.010 |  |
| 2026-12-05 17:05:19 | Norwood (Kelani Ganga) | 0.78 | 🟢 Normal | -0.010 |  |
| 2026-12-05 17:01:24 | Nawalapitiya (Mahaweli Ganga) | 1.14 | 🟢 Normal | -0.010 |  |
| 2026-12-05 17:03:55 | Glencourse (Kelani Ganga) | 9.83 | 🟢 Normal | -0.010 |  |
| 2026-12-05 17:13:46 | Baddegama (Gin Ganga) | 2.56 | 🟢 Normal | -0.018 |  |
| 2026-12-05 17:07:17 | Ellagawa (Kalu Ganga) | 5.28 | 🟢 Normal | -0.018 |  |
| 2026-12-05 17:01:38 | Moragaswewa (Deduru Oya) | 2.38 | 🟢 Normal | -0.022 |  |
| 2026-12-05 17:01:03 | Horowpothana (Yan Oya) | 3.05 | 🟢 Normal | -0.030 |  |
| 2026-12-05 17:02:50 | Hanwella (Kelani Ganga) | 1.75 | 🟢 Normal | -0.030 |  |
| 2026-12-05 17:04:12 | Wellawaya (Kirindi Oya) | 1.19 | 🟢 Normal | -0.040 |  |
| 2026-12-05 17:02:19 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.90 | 🟢 Normal | -0.040 |  |
| 2026-12-05 17:08:41 | Thaldena (Mahaweli Ganga) | 0.96 | 🟢 Normal | -0.046 |  |
| 2026-12-05 17:05:54 | Putupaula (Kalu Ganga) | 1.18 | 🟢 Normal | -0.050 |  |
| 2026-12-05 17:06:24 | Nagalagam Street (Kelani Ganga) | 0.34 | 🟢 Normal | -0.059 |  |
| 2026-12-05 17:03:04 | Deraniyagala (Kelani Ganga) | 0.52 | 🟢 Normal | -0.060 |  |
| 2026-12-05 17:02:30 | Nakkala (Kumbukkan Oya) | 1.55 | 🟢 Normal | -0.066 |  |
| 2026-12-05 17:09:53 | Magura (Kalu Ganga) | 2.69 | 🟢 Normal | -0.108 |  |
| 2026-12-05 17:04:05 | Weraganthota (Mahaweli Ganga) | -1.86 | 🟢 Normal | -0.801 |  |

## River Water Level Charts by Station

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)