# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--05_21:11:53-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **334,560 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Manampitiya — Alert; 🟡 Padiyathalawa — Alert; 🟡 Panadugama — Alert; 🟡 Thalgahagoda — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **36** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-05 21:11:53 | Ellagawa (Kalu Ganga) | 5.08 | 🟢 Normal | -0.062 |  |
| 2026-12-05 21:10:06 | Urawa (Nilwala Ganga) | 1.50 | 🟢 Normal | -0.046 |  |
| 2026-12-05 21:07:57 | Norwood (Kelani Ganga) | 0.84 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-05 21:07:47 | Rathnapura (Kalu Ganga) | 1.51 | 🟢 Normal | 0.000 |  |
| 2026-12-05 21:07:13 | Pitabeddara (Nilwala Ganga) | 1.98 | 🟢 Normal | -0.038 |  |
| 2026-12-05 21:06:40 | Thalgahagoda (Nilwala Ganga) | 1.51 | 🟡 Alert | 0.000 |  |
| 2026-12-05 21:06:34 | Putupaula (Kalu Ganga) | 1.20 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-05 21:06:33 | Magura (Kalu Ganga) | 2.40 | 🟢 Normal | -0.054 |  |
| 2026-12-05 21:06:27 | Horowpothana (Yan Oya) | 3.82 | 🟢 Normal | 0.354 | 🔺 Rising |
| 2026-12-05 21:06:26 | Katharagama (Menik Ganga) | -0.04 | 🟢 Normal | 0.000 |  |
| 2026-12-05 21:06:00 | Thawalama (Gin Ganga) | 2.22 | 🟢 Normal | 0.038 | 🔺 Rising |
| 2026-12-05 21:05:58 | Thanamalwila (Kirindi Oya) | 1.12 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-05 21:05:37 | Holombuwa (Kelani Ganga) | 0.80 | 🟢 Normal | 0.000 |  |
| 2026-12-05 21:05:36 | Baddegama (Gin Ganga) | 2.39 | 🟢 Normal | -0.010 |  |
| 2026-12-05 21:05:34 | Nagalagam Street (Kelani Ganga) | 0.61 | 🟢 Normal | 0.092 | 🔺 Rising |
| 2026-12-05 21:05:20 | Peradeniya (Mahaweli Ganga) | 2.96 | 🟢 Normal | 0.061 | 🔺 Rising |
| 2026-12-05 21:05:20 | Padiyathalawa (Maduru Oya) | 4.00 | 🟡 Alert | 0.050 | 🔺 Rising |
| 2026-12-05 21:04:59 | Panadugama (Nilwala Ganga) | 5.12 | 🟡 Alert | 0.020 | 🔺 Rising |
| 2026-12-05 21:04:38 | Moragaswewa (Deduru Oya) | 2.66 | 🟢 Normal | 0.238 | 🔺 Rising |
| 2026-12-05 21:04:37 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.77 | 🟢 Normal | -0.044 |  |
| 2026-12-05 21:04:08 | Nakkala (Kumbukkan Oya) | 1.70 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-05 21:03:18 | Yaka Wewa (Ma Oya) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-05 21:03:18 | Kithulgala (Kelani Ganga) | 1.67 | 🟢 Normal | -0.010 |  |
| 2026-12-05 21:03:15 | Giriulla (Maha Oya) | 1.85 | 🟢 Normal | 0.052 | 🔺 Rising |
| 2026-12-05 21:03:08 | Thaldena (Mahaweli Ganga) | 1.32 | 🟢 Normal | 0.000 |  |
| 2026-12-05 21:03:05 | Wellawaya (Kirindi Oya) | 1.13 | 🟢 Normal | -0.010 |  |
| 2026-12-05 21:03:00 | Glencourse (Kelani Ganga) | 9.95 | 🟢 Normal | 0.050 | 🔺 Rising |
| 2026-12-05 21:02:57 | Badalgama (Maha Oya) | 2.79 | 🟢 Normal | 0.041 | 🔺 Rising |
| 2026-12-05 21:02:56 | Deraniyagala (Kelani Ganga) | 0.53 | 🟢 Normal | 0.072 | 🔺 Rising |
| 2026-12-05 21:02:47 | Nawalapitiya (Mahaweli Ganga) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-05 21:02:44 | Siyambalanduwa (Heda Oya) | 1.05 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-05 21:02:16 | Hanwella (Kelani Ganga) | 1.68 | 🟢 Normal | 0.000 |  |
| 2026-12-05 21:02:02 | Kuda Oya (Kirindi Oya) | 1.54 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-05 21:01:56 | Moraketiya (Walawe Ganga) | 1.74 | 🟢 Normal | 0.000 |  |
| 2026-12-05 21:01:43 | Manampitiya (Mahaweli Ganga) | 3.16 | 🟡 Alert | 0.060 | 🔺 Rising |
| 2026-12-05 21:01:25 | Dunamale (Aththanagalu Oya) | 2.01 | 🟢 Normal | 0.011 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-05 21:01:43 | Manampitiya (Mahaweli Ganga) | 3.16 | 🟡 Alert | 0.060 | 🔺 Rising |
| 2026-12-05 21:05:20 | Padiyathalawa (Maduru Oya) | 4.00 | 🟡 Alert | 0.050 | 🔺 Rising |
| 2026-12-05 21:04:59 | Panadugama (Nilwala Ganga) | 5.12 | 🟡 Alert | 0.020 | 🔺 Rising |
| 2026-12-05 21:06:40 | Thalgahagoda (Nilwala Ganga) | 1.51 | 🟡 Alert | 0.000 |  |
| 2026-12-05 18:04:04 | Weraganthota (Mahaweli Ganga) | -0.45 | 🟢 Normal | 1.410 | 🔺 Rising |
| 2026-12-05 21:06:27 | Horowpothana (Yan Oya) | 3.82 | 🟢 Normal | 0.354 | 🔺 Rising |
| 2026-12-05 21:04:38 | Moragaswewa (Deduru Oya) | 2.66 | 🟢 Normal | 0.238 | 🔺 Rising |
| 2026-12-05 21:05:34 | Nagalagam Street (Kelani Ganga) | 0.61 | 🟢 Normal | 0.092 | 🔺 Rising |
| 2026-12-05 21:02:56 | Deraniyagala (Kelani Ganga) | 0.53 | 🟢 Normal | 0.072 | 🔺 Rising |
| 2026-12-05 21:05:20 | Peradeniya (Mahaweli Ganga) | 2.96 | 🟢 Normal | 0.061 | 🔺 Rising |
| 2026-12-05 21:03:15 | Giriulla (Maha Oya) | 1.85 | 🟢 Normal | 0.052 | 🔺 Rising |
| 2026-12-05 21:03:00 | Glencourse (Kelani Ganga) | 9.95 | 🟢 Normal | 0.050 | 🔺 Rising |
| 2026-12-05 21:02:57 | Badalgama (Maha Oya) | 2.79 | 🟢 Normal | 0.041 | 🔺 Rising |
| 2026-12-05 21:06:00 | Thawalama (Gin Ganga) | 2.22 | 🟢 Normal | 0.038 | 🔺 Rising |
| 2026-12-05 21:07:57 | Norwood (Kelani Ganga) | 0.84 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-05 21:04:08 | Nakkala (Kumbukkan Oya) | 1.70 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-05 21:06:34 | Putupaula (Kalu Ganga) | 1.20 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-05 21:01:25 | Dunamale (Aththanagalu Oya) | 2.01 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-05 21:02:02 | Kuda Oya (Kirindi Oya) | 1.54 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-05 21:02:44 | Siyambalanduwa (Heda Oya) | 1.05 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-05 21:05:58 | Thanamalwila (Kirindi Oya) | 1.12 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-05 21:02:47 | Nawalapitiya (Mahaweli Ganga) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-05 21:03:18 | Yaka Wewa (Ma Oya) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-05 18:09:42 | Galgamuwa (Mee Oya) | 0.51 | 🟢 Normal | 0.000 |  |
| 2026-12-05 21:02:16 | Hanwella (Kelani Ganga) | 1.68 | 🟢 Normal | 0.000 |  |
| 2026-12-05 21:01:56 | Moraketiya (Walawe Ganga) | 1.74 | 🟢 Normal | 0.000 |  |
| 2026-12-05 21:03:08 | Thaldena (Mahaweli Ganga) | 1.32 | 🟢 Normal | 0.000 |  |
| 2026-12-05 21:06:26 | Katharagama (Menik Ganga) | -0.04 | 🟢 Normal | 0.000 |  |
| 2026-12-05 21:05:37 | Holombuwa (Kelani Ganga) | 0.80 | 🟢 Normal | 0.000 |  |
| 2026-12-05 21:07:47 | Rathnapura (Kalu Ganga) | 1.51 | 🟢 Normal | 0.000 |  |
| 2026-12-05 18:05:19 | Thanthirimale (Malwathu Oya) | 1.73 | 🟢 Normal | 0.000 |  |
| 2026-12-05 21:03:05 | Wellawaya (Kirindi Oya) | 1.13 | 🟢 Normal | -0.010 |  |
| 2026-12-05 21:05:36 | Baddegama (Gin Ganga) | 2.39 | 🟢 Normal | -0.010 |  |
| 2026-12-05 21:03:18 | Kithulgala (Kelani Ganga) | 1.67 | 🟢 Normal | -0.010 |  |
| 2026-12-05 21:07:13 | Pitabeddara (Nilwala Ganga) | 1.98 | 🟢 Normal | -0.038 |  |
| 2026-12-05 21:04:37 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.77 | 🟢 Normal | -0.044 |  |
| 2026-12-05 21:10:06 | Urawa (Nilwala Ganga) | 1.50 | 🟢 Normal | -0.046 |  |
| 2026-12-05 21:06:33 | Magura (Kalu Ganga) | 2.40 | 🟢 Normal | -0.054 |  |
| 2026-12-05 21:11:53 | Ellagawa (Kalu Ganga) | 5.08 | 🟢 Normal | -0.062 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)