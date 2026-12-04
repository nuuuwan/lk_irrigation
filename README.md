# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--04_05:36:07-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **333,040 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Magura — Alert; 🟡 Kalawellawa (Millakanda) — Alert; 🟡 Thalgahagoda — Alert; 🟡 Panadugama — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **15** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-04 05:36:07 | Horowpothana (Yan Oya) | 3.79 | 🟢 Normal | -0.032 |  |
| 2026-12-04 05:20:59 | Panadugama (Nilwala Ganga) | 5.14 | 🟡 Alert | -0.016 |  |
| 2026-12-04 05:11:24 | Katharagama (Menik Ganga) | 0.01 | 🟢 Normal | 0.000 |  |
| 2026-12-04 05:08:38 | Rathnapura (Kalu Ganga) | 2.18 | 🟢 Normal | -0.067 |  |
| 2026-12-04 05:07:37 | Hanwella (Kelani Ganga) | 2.95 | 🟢 Normal | -0.052 |  |
| 2026-12-04 05:07:37 | Holombuwa (Kelani Ganga) | 0.90 | 🟢 Normal | -0.020 |  |
| 2026-12-04 05:07:23 | Padiyathalawa (Maduru Oya) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-04 05:06:09 | Badalgama (Maha Oya) | 3.29 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-04 05:06:05 | Thanamalwila (Kirindi Oya) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-12-04 05:04:30 | Kithulgala (Kelani Ganga) | 1.69 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-04 05:04:28 | Giriulla (Maha Oya) | 2.09 | 🟢 Normal | -0.030 |  |
| 2026-12-04 05:04:22 | Siyambalanduwa (Heda Oya) | 1.31 | 🟢 Normal | -0.127 |  |
| 2026-12-04 05:04:19 | Wellawaya (Kirindi Oya) | 1.45 | 🟢 Normal | 0.077 | 🔺 Rising |
| 2026-12-04 05:04:08 | Manampitiya (Mahaweli Ganga) | 2.56 | 🟢 Normal | -0.020 |  |
| 2026-12-04 05:03:54 | Thawalama (Gin Ganga) | 2.72 | 🟢 Normal | -0.336 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-04 00:16:30 | Magura (Kalu Ganga) | 4.87 | 🟡 Alert | 432.000 | 🔺 Rising |
| 2026-12-04 04:52:59 | Kalawellawa (Millakanda) (Kalu Ganga) | 5.11 | 🟡 Alert | 0.006 | 🔺 Rising |
| 2026-12-04 05:01:10 | Thalgahagoda (Nilwala Ganga) | 1.52 | 🟡 Alert | 0.000 |  |
| 2026-12-04 05:20:59 | Panadugama (Nilwala Ganga) | 5.14 | 🟡 Alert | -0.016 |  |
| 2026-12-04 04:17:38 | Baddegama (Gin Ganga) | 3.01 | 🟢 Normal | 0.101 | 🔺 Rising |
| 2026-12-04 05:04:19 | Wellawaya (Kirindi Oya) | 1.45 | 🟢 Normal | 0.077 | 🔺 Rising |
| 2026-12-04 05:06:09 | Badalgama (Maha Oya) | 3.29 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-04 05:04:30 | Kithulgala (Kelani Ganga) | 1.69 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-03 18:00:08 | Weraganthota (Mahaweli Ganga) | -1.58 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-04 05:02:42 | Moragaswewa (Deduru Oya) | 1.67 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-04 05:01:40 | Ellagawa (Kalu Ganga) | 5.76 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-04 04:19:44 | Putupaula (Kalu Ganga) | 1.48 | 🟢 Normal | 0.008 | 🔺 Rising |
| 2026-12-03 18:04:44 | Galgamuwa (Mee Oya) | 0.39 | 🟢 Normal | 0.000 |  |
| 2026-12-04 05:02:55 | Norwood (Kelani Ganga) | 0.83 | 🟢 Normal | 0.000 |  |
| 2026-12-04 05:07:23 | Padiyathalawa (Maduru Oya) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-04 05:11:24 | Katharagama (Menik Ganga) | 0.01 | 🟢 Normal | 0.000 |  |
| 2026-12-04 05:01:49 | Kuda Oya (Kirindi Oya) | 1.63 | 🟢 Normal | 0.000 |  |
| 2026-12-04 05:06:05 | Thanamalwila (Kirindi Oya) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-12-04 04:52:30 | Deraniyagala (Kelani Ganga) | 0.79 | 🟢 Normal | -0.006 |  |
| 2026-12-04 05:03:19 | Nawalapitiya (Mahaweli Ganga) | 1.24 | 🟢 Normal | -0.011 |  |
| 2026-12-04 05:07:37 | Holombuwa (Kelani Ganga) | 0.90 | 🟢 Normal | -0.020 |  |
| 2026-12-04 05:04:08 | Manampitiya (Mahaweli Ganga) | 2.56 | 🟢 Normal | -0.020 |  |
| 2026-12-04 04:05:13 | Urawa (Nilwala Ganga) | 1.02 | 🟢 Normal | -0.027 |  |
| 2026-12-04 04:05:02 | Thaldena (Mahaweli Ganga) | 0.73 | 🟢 Normal | -0.029 |  |
| 2026-12-04 05:04:28 | Giriulla (Maha Oya) | 2.09 | 🟢 Normal | -0.030 |  |
| 2026-12-04 05:36:07 | Horowpothana (Yan Oya) | 3.79 | 🟢 Normal | -0.032 |  |
| 2026-12-04 05:02:25 | Nagalagam Street (Kelani Ganga) | 0.52 | 🟢 Normal | -0.037 |  |
| 2026-12-04 05:03:10 | Dunamale (Aththanagalu Oya) | 3.10 | 🟢 Normal | -0.040 |  |
| 2026-12-04 05:02:11 | Yaka Wewa (Ma Oya) | 1.10 | 🟢 Normal | -0.040 |  |
| 2026-12-04 05:00:22 | Moraketiya (Walawe Ganga) | 1.60 | 🟢 Normal | -0.050 |  |
| 2026-12-04 05:07:37 | Hanwella (Kelani Ganga) | 2.95 | 🟢 Normal | -0.052 |  |
| 2026-12-04 05:02:59 | Nakkala (Kumbukkan Oya) | 1.66 | 🟢 Normal | -0.058 |  |
| 2026-12-04 05:08:38 | Rathnapura (Kalu Ganga) | 2.18 | 🟢 Normal | -0.067 |  |
| 2026-12-04 05:03:08 | Pitabeddara (Nilwala Ganga) | 1.48 | 🟢 Normal | -0.081 |  |
| 2026-12-04 05:03:08 | Peradeniya (Mahaweli Ganga) | 2.41 | 🟢 Normal | -0.081 |  |
| 2026-12-04 05:01:26 | Glencourse (Kelani Ganga) | 10.69 | 🟢 Normal | -0.102 |  |
| 2026-12-04 05:04:22 | Siyambalanduwa (Heda Oya) | 1.31 | 🟢 Normal | -0.127 |  |
| 2026-12-03 18:03:03 | Thanthirimale (Malwathu Oya) | 2.32 | 🟢 Normal | -0.142 |  |
| 2026-12-04 05:03:54 | Thawalama (Gin Ganga) | 2.72 | 🟢 Normal | -0.336 |  |

## River Water Level Charts by Station

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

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

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)