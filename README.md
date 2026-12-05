# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--05_19:02:54-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **334,463 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Manampitiya — Alert; 🟡 Thalgahagoda — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **13** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-05 19:02:54 | Pitabeddara (Nilwala Ganga) | 2.80 | 🟢 Normal | 0.736 | 🔺 Rising |
| 2026-12-05 19:02:38 | Katharagama (Menik Ganga) | -0.05 | 🟢 Normal | 0.000 |  |
| 2026-12-05 19:02:26 | Putupaula (Kalu Ganga) | 1.15 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-05 19:02:21 | Nagalagam Street (Kelani Ganga) | 0.40 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-05 19:02:20 | Nawalapitiya (Mahaweli Ganga) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-05 19:02:15 | Wellawaya (Kirindi Oya) | 1.15 | 🟢 Normal | -0.020 |  |
| 2026-12-05 19:02:13 | Moragaswewa (Deduru Oya) | 2.37 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-05 19:01:46 | Kuda Oya (Kirindi Oya) | 1.53 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-05 19:01:42 | Yaka Wewa (Ma Oya) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-05 19:01:25 | Siyambalanduwa (Heda Oya) | 0.98 | 🟢 Normal | 0.000 |  |
| 2026-12-05 19:01:21 | Dunamale (Aththanagalu Oya) | 2.00 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-05 19:01:05 | Nakkala (Kumbukkan Oya) | 1.56 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-05 19:01:05 | Holombuwa (Kelani Ganga) | 0.82 | 🟢 Normal | -0.021 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-05 18:01:26 | Manampitiya (Mahaweli Ganga) | 3.00 | 🟡 Alert | 0.051 | 🔺 Rising |
| 2026-12-05 18:01:25 | Thalgahagoda (Nilwala Ganga) | 1.51 | 🟡 Alert | 0.000 |  |
| 2026-12-05 18:11:00 | Padiyathalawa (Maduru Oya) | 3.70 | 🟢 Normal | 1.416 | 🔺 Rising |
| 2026-12-05 18:04:04 | Weraganthota (Mahaweli Ganga) | -0.45 | 🟢 Normal | 1.410 | 🔺 Rising |
| 2026-12-05 19:02:54 | Pitabeddara (Nilwala Ganga) | 2.80 | 🟢 Normal | 0.736 | 🔺 Rising |
| 2026-12-05 18:05:48 | Panadugama (Nilwala Ganga) | 4.95 | 🟢 Normal | 0.236 | 🔺 Rising |
| 2026-12-05 18:03:54 | Thaldena (Mahaweli Ganga) | 1.05 | 🟢 Normal | 0.098 | 🔺 Rising |
| 2026-12-05 18:02:14 | Giriulla (Maha Oya) | 1.65 | 🟢 Normal | 0.072 | 🔺 Rising |
| 2026-12-05 18:18:30 | Horowpothana (Yan Oya) | 3.12 | 🟢 Normal | 0.054 | 🔺 Rising |
| 2026-12-05 18:07:35 | Peradeniya (Mahaweli Ganga) | 2.80 | 🟢 Normal | 0.038 | 🔺 Rising |
| 2026-12-05 19:02:21 | Nagalagam Street (Kelani Ganga) | 0.40 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-05 19:01:05 | Nakkala (Kumbukkan Oya) | 1.56 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-05 19:01:21 | Dunamale (Aththanagalu Oya) | 2.00 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-05 19:02:26 | Putupaula (Kalu Ganga) | 1.15 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-05 18:01:34 | Glencourse (Kelani Ganga) | 9.84 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-05 19:02:13 | Moragaswewa (Deduru Oya) | 2.37 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-05 19:01:46 | Kuda Oya (Kirindi Oya) | 1.53 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-05 19:02:20 | Nawalapitiya (Mahaweli Ganga) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-05 19:01:42 | Yaka Wewa (Ma Oya) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-05 18:09:42 | Galgamuwa (Mee Oya) | 0.51 | 🟢 Normal | 0.000 |  |
| 2026-12-05 18:04:53 | Norwood (Kelani Ganga) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-05 18:01:19 | Moraketiya (Walawe Ganga) | 1.77 | 🟢 Normal | 0.000 |  |
| 2026-12-05 19:01:25 | Siyambalanduwa (Heda Oya) | 0.98 | 🟢 Normal | 0.000 |  |
| 2026-12-05 19:02:38 | Katharagama (Menik Ganga) | -0.05 | 🟢 Normal | 0.000 |  |
| 2026-12-05 18:02:34 | Badalgama (Maha Oya) | 2.75 | 🟢 Normal | 0.000 |  |
| 2026-12-05 18:05:19 | Thanthirimale (Malwathu Oya) | 1.73 | 🟢 Normal | 0.000 |  |
| 2026-12-05 18:16:55 | Urawa (Nilwala Ganga) | 1.59 | 🟢 Normal | 0.000 |  |
| 2026-12-05 18:01:35 | Thanamalwila (Kirindi Oya) | 1.11 | 🟢 Normal | 0.000 |  |
| 2026-12-05 18:00:52 | Rathnapura (Kalu Ganga) | 1.56 | 🟢 Normal | -0.011 |  |
| 2026-12-05 19:02:15 | Wellawaya (Kirindi Oya) | 1.15 | 🟢 Normal | -0.020 |  |
| 2026-12-05 18:02:12 | Hanwella (Kelani Ganga) | 1.73 | 🟢 Normal | -0.020 |  |
| 2026-12-05 19:01:05 | Holombuwa (Kelani Ganga) | 0.82 | 🟢 Normal | -0.021 |  |
| 2026-12-05 18:05:27 | Deraniyagala (Kelani Ganga) | 0.49 | 🟢 Normal | -0.029 |  |
| 2026-12-05 18:02:20 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.87 | 🟢 Normal | -0.030 |  |
| 2026-12-05 18:01:43 | Ellagawa (Kalu Ganga) | 5.24 | 🟢 Normal | -0.044 |  |
| 2026-12-05 18:02:29 | Thawalama (Gin Ganga) | 2.23 | 🟢 Normal | -0.055 |  |
| 2026-12-05 18:10:33 | Baddegama (Gin Ganga) | 2.50 | 🟢 Normal | -0.063 |  |
| 2026-12-05 18:01:47 | Kithulgala (Kelani Ganga) | 1.68 | 🟢 Normal | -0.109 |  |
| 2026-12-05 18:03:27 | Magura (Kalu Ganga) | 2.57 | 🟢 Normal | -0.134 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)