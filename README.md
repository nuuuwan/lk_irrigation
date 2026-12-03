# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--04_04:19:44-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **333,009 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Magura — Alert; 🟡 Kalawellawa (Millakanda) — Alert; 🟡 Thalgahagoda — Alert; 🟡 Panadugama — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **33** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-04 04:19:44 | Putupaula (Kalu Ganga) | 1.48 | 🟢 Normal | 0.008 | 🔺 Rising |
| 2026-12-04 04:17:38 | Baddegama (Gin Ganga) | 3.01 | 🟢 Normal | 0.101 | 🔺 Rising |
| 2026-12-04 04:16:29 | Kuda Oya (Kirindi Oya) | 1.63 | 🟢 Normal | 0.000 |  |
| 2026-12-04 04:15:39 | Thawalama (Gin Ganga) | 2.99 | 🟢 Normal | -0.328 |  |
| 2026-12-04 04:14:56 | Rathnapura (Kalu Ganga) | 2.24 | 🟢 Normal | -0.037 |  |
| 2026-12-04 04:13:33 | Nagalagam Street (Kelani Ganga) | 0.55 | 🟢 Normal | -0.089 |  |
| 2026-12-04 04:11:50 | Thanamalwila (Kirindi Oya) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-12-04 04:10:11 | Hanwella (Kelani Ganga) | 3.00 | 🟢 Normal | -0.051 |  |
| 2026-12-04 04:08:46 | Nawalapitiya (Mahaweli Ganga) | 1.25 | 🟢 Normal | -0.028 |  |
| 2026-12-04 04:08:07 | Thanamalwila (Kirindi Oya) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-12-04 04:07:35 | Panadugama (Nilwala Ganga) | 5.16 | 🟡 Alert | -0.027 |  |
| 2026-12-04 04:06:53 | Padiyathalawa (Maduru Oya) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-04 04:05:13 | Urawa (Nilwala Ganga) | 1.02 | 🟢 Normal | -0.027 |  |
| 2026-12-04 04:05:06 | Katharagama (Menik Ganga) | 0.01 | 🟢 Normal | 0.000 |  |
| 2026-12-04 04:05:02 | Thaldena (Mahaweli Ganga) | 0.73 | 🟢 Normal | -0.029 |  |
| 2026-12-04 04:04:40 | Giriulla (Maha Oya) | 2.12 | 🟢 Normal | -0.059 |  |
| 2026-12-04 04:04:33 | Badalgama (Maha Oya) | 3.25 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-04 04:04:05 | Peradeniya (Mahaweli Ganga) | 2.49 | 🟢 Normal | -0.088 |  |
| 2026-12-04 04:04:03 | Manampitiya (Mahaweli Ganga) | 2.58 | 🟢 Normal | -0.042 |  |
| 2026-12-04 04:03:49 | Pitabeddara (Nilwala Ganga) | 1.56 | 🟢 Normal | -0.040 |  |
| 2026-12-04 04:03:29 | Horowpothana (Yan Oya) | 3.84 | 🟢 Normal | -0.029 |  |
| 2026-12-04 04:02:57 | Dunamale (Aththanagalu Oya) | 3.14 | 🟢 Normal | -0.021 |  |
| 2026-12-04 04:02:50 | Yaka Wewa (Ma Oya) | 1.14 | 🟢 Normal | -0.022 |  |
| 2026-12-04 04:02:49 | Siyambalanduwa (Heda Oya) | 1.44 | 🟢 Normal | -0.041 |  |
| 2026-12-04 04:02:45 | Moragaswewa (Deduru Oya) | 1.65 | 🟢 Normal | 0.069 | 🔺 Rising |
| 2026-12-04 04:02:29 | Glencourse (Kelani Ganga) | 10.79 | 🟢 Normal | -0.099 |  |
| 2026-12-04 04:02:28 | Kithulgala (Kelani Ganga) | 1.65 | 🟢 Normal | -0.040 |  |
| 2026-12-04 04:02:15 | Wellawaya (Kirindi Oya) | 1.37 | 🟢 Normal | 0.102 | 🔺 Rising |
| 2026-12-04 04:01:50 | Norwood (Kelani Ganga) | 0.83 | 🟢 Normal | 0.000 |  |
| 2026-12-04 04:01:33 | Thalgahagoda (Nilwala Ganga) | 1.52 | 🟡 Alert | 0.136 | 🔺 Rising |
| 2026-12-04 04:01:13 | Nakkala (Kumbukkan Oya) | 1.72 | 🟢 Normal | -0.127 |  |
| 2026-12-04 04:01:03 | Ellagawa (Kalu Ganga) | 5.75 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-04 04:00:13 | Moraketiya (Walawe Ganga) | 1.65 | 🟢 Normal | -0.025 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-04 00:16:30 | Magura (Kalu Ganga) | 4.87 | 🟡 Alert | 432.000 | 🔺 Rising |
| 2026-12-04 03:04:30 | Kalawellawa (Millakanda) (Kalu Ganga) | 5.10 | 🟡 Alert | 0.923 | 🔺 Rising |
| 2026-12-04 04:01:33 | Thalgahagoda (Nilwala Ganga) | 1.52 | 🟡 Alert | 0.136 | 🔺 Rising |
| 2026-12-04 04:07:35 | Panadugama (Nilwala Ganga) | 5.16 | 🟡 Alert | -0.027 |  |
| 2026-12-04 04:02:15 | Wellawaya (Kirindi Oya) | 1.37 | 🟢 Normal | 0.102 | 🔺 Rising |
| 2026-12-04 04:17:38 | Baddegama (Gin Ganga) | 3.01 | 🟢 Normal | 0.101 | 🔺 Rising |
| 2026-12-04 04:02:45 | Moragaswewa (Deduru Oya) | 1.65 | 🟢 Normal | 0.069 | 🔺 Rising |
| 2026-12-03 18:00:08 | Weraganthota (Mahaweli Ganga) | -1.58 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-04 04:01:03 | Ellagawa (Kalu Ganga) | 5.75 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-04 04:04:33 | Badalgama (Maha Oya) | 3.25 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-04 04:19:44 | Putupaula (Kalu Ganga) | 1.48 | 🟢 Normal | 0.008 | 🔺 Rising |
| 2026-12-03 18:04:44 | Galgamuwa (Mee Oya) | 0.39 | 🟢 Normal | 0.000 |  |
| 2026-12-04 04:01:50 | Norwood (Kelani Ganga) | 0.83 | 🟢 Normal | 0.000 |  |
| 2026-12-04 04:06:53 | Padiyathalawa (Maduru Oya) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-04 04:05:06 | Katharagama (Menik Ganga) | 0.01 | 🟢 Normal | 0.000 |  |
| 2026-12-04 04:16:29 | Kuda Oya (Kirindi Oya) | 1.63 | 🟢 Normal | 0.000 |  |
| 2026-12-04 04:11:50 | Thanamalwila (Kirindi Oya) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-12-04 03:06:09 | Holombuwa (Kelani Ganga) | 0.94 | 🟢 Normal | -0.010 |  |
| 2026-12-04 04:02:57 | Dunamale (Aththanagalu Oya) | 3.14 | 🟢 Normal | -0.021 |  |
| 2026-12-04 04:02:50 | Yaka Wewa (Ma Oya) | 1.14 | 🟢 Normal | -0.022 |  |
| 2026-12-04 04:00:13 | Moraketiya (Walawe Ganga) | 1.65 | 🟢 Normal | -0.025 |  |
| 2026-12-04 04:05:13 | Urawa (Nilwala Ganga) | 1.02 | 🟢 Normal | -0.027 |  |
| 2026-12-04 04:08:46 | Nawalapitiya (Mahaweli Ganga) | 1.25 | 🟢 Normal | -0.028 |  |
| 2026-12-04 04:03:29 | Horowpothana (Yan Oya) | 3.84 | 🟢 Normal | -0.029 |  |
| 2026-12-04 04:05:02 | Thaldena (Mahaweli Ganga) | 0.73 | 🟢 Normal | -0.029 |  |
| 2026-12-04 04:14:56 | Rathnapura (Kalu Ganga) | 2.24 | 🟢 Normal | -0.037 |  |
| 2026-12-04 04:03:49 | Pitabeddara (Nilwala Ganga) | 1.56 | 🟢 Normal | -0.040 |  |
| 2026-12-04 04:02:28 | Kithulgala (Kelani Ganga) | 1.65 | 🟢 Normal | -0.040 |  |
| 2026-12-04 04:02:49 | Siyambalanduwa (Heda Oya) | 1.44 | 🟢 Normal | -0.041 |  |
| 2026-12-04 04:04:03 | Manampitiya (Mahaweli Ganga) | 2.58 | 🟢 Normal | -0.042 |  |
| 2026-12-04 04:10:11 | Hanwella (Kelani Ganga) | 3.00 | 🟢 Normal | -0.051 |  |
| 2026-12-04 04:04:40 | Giriulla (Maha Oya) | 2.12 | 🟢 Normal | -0.059 |  |
| 2026-12-04 04:04:05 | Peradeniya (Mahaweli Ganga) | 2.49 | 🟢 Normal | -0.088 |  |
| 2026-12-04 04:13:33 | Nagalagam Street (Kelani Ganga) | 0.55 | 🟢 Normal | -0.089 |  |
| 2026-12-04 04:02:29 | Glencourse (Kelani Ganga) | 10.79 | 🟢 Normal | -0.099 |  |
| 2026-12-04 04:01:13 | Nakkala (Kumbukkan Oya) | 1.72 | 🟢 Normal | -0.127 |  |
| 2026-12-03 18:03:03 | Thanthirimale (Malwathu Oya) | 2.32 | 🟢 Normal | -0.142 |  |
| 2026-12-04 04:15:39 | Thawalama (Gin Ganga) | 2.99 | 🟢 Normal | -0.328 |  |
| 2026-12-04 03:10:28 | Deraniyagala (Kelani Ganga) | 0.80 | 🟢 Normal | -4.154 |  |

## River Water Level Charts by Station

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)