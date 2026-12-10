# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--11_03:26:23-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **339,235 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Thanthirimale — Alert; 🟡 Manampitiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **34** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-11 03:26:23 | Horowpothana (Yan Oya) | 3.05 | 🟢 Normal | -0.152 |  |
| 2026-12-11 03:25:39 | Dunamale (Aththanagalu Oya) | 1.56 | 🟢 Normal | -0.016 |  |
| 2026-12-11 03:16:31 | Magura (Kalu Ganga) | 1.73 | 🟢 Normal | -0.102 |  |
| 2026-12-11 03:15:32 | Holombuwa (Kelani Ganga) | 0.95 | 🟢 Normal | -0.009 |  |
| 2026-12-11 03:14:26 | Moragaswewa (Deduru Oya) | 4.06 | 🟢 Normal | -0.100 |  |
| 2026-12-11 03:12:52 | Baddegama (Gin Ganga) | 1.32 | 🟢 Normal | 0.018 | 🔺 Rising |
| 2026-12-11 03:10:52 | Putupaula (Kalu Ganga) | 0.70 | 🟢 Normal | 0.125 | 🔺 Rising |
| 2026-12-11 03:10:46 | Pitabeddara (Nilwala Ganga) | 1.17 | 🟢 Normal | -0.003 |  |
| 2026-12-11 03:09:51 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.31 | 🟢 Normal | 0.079 | 🔺 Rising |
| 2026-12-11 03:09:18 | Nagalagam Street (Kelani Ganga) | 0.82 | 🟢 Normal | 0.138 | 🔺 Rising |
| 2026-12-11 03:05:45 | Giriulla (Maha Oya) | 2.26 | 🟢 Normal | -0.019 |  |
| 2026-12-11 03:05:39 | Thanamalwila (Kirindi Oya) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-12-11 03:05:37 | Peradeniya (Mahaweli Ganga) | 3.00 | 🟢 Normal | -0.046 |  |
| 2026-12-11 03:05:30 | Katharagama (Menik Ganga) | 1.50 | 🟢 Normal | 0.000 |  |
| 2026-12-11 03:05:23 | Manampitiya (Mahaweli Ganga) | 4.15 | 🟡 Alert | -0.037 |  |
| 2026-12-11 03:04:55 | Hanwella (Kelani Ganga) | 1.85 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-11 03:04:47 | Panadugama (Nilwala Ganga) | 3.75 | 🟢 Normal | -0.020 |  |
| 2026-12-11 03:04:44 | Thaldena (Mahaweli Ganga) | 1.17 | 🟢 Normal | -0.010 |  |
| 2026-12-11 03:04:42 | Norwood (Kelani Ganga) | 0.86 | 🟢 Normal | -0.010 |  |
| 2026-12-11 03:04:32 | Urawa (Nilwala Ganga) | 0.83 | 🟢 Normal | -0.010 |  |
| 2026-12-11 03:04:31 | Badalgama (Maha Oya) | 3.42 | 🟢 Normal | -0.029 |  |
| 2026-12-11 03:04:00 | Rathnapura (Kalu Ganga) | 1.61 | 🟢 Normal | -0.023 |  |
| 2026-12-11 03:03:54 | Siyambalanduwa (Heda Oya) | 1.25 | 🟢 Normal | -0.019 |  |
| 2026-12-11 03:03:32 | Thalgahagoda (Nilwala Ganga) | 1.08 | 🟢 Normal | 0.032 | 🔺 Rising |
| 2026-12-11 03:03:15 | Kuda Oya (Kirindi Oya) | 1.70 | 🟢 Normal | -0.005 |  |
| 2026-12-11 03:02:22 | Thawalama (Gin Ganga) | 1.64 | 🟢 Normal | 0.000 |  |
| 2026-12-11 03:02:21 | Ellagawa (Kalu Ganga) | 5.18 | 🟢 Normal | -0.020 |  |
| 2026-12-11 03:02:13 | Wellawaya (Kirindi Oya) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-11 03:02:07 | Padiyathalawa (Maduru Oya) | 1.40 | 🟢 Normal | 0.000 |  |
| 2026-12-11 03:01:58 | Kithulgala (Kelani Ganga) | 1.82 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-11 03:01:02 | Nakkala (Kumbukkan Oya) | 1.80 | 🟢 Normal | -0.020 |  |
| 2026-12-11 03:00:58 | Moraketiya (Walawe Ganga) | 1.74 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-11 03:00:56 | Glencourse (Kelani Ganga) | 10.20 | 🟢 Normal | 0.051 | 🔺 Rising |
| 2026-12-11 02:58:51 | Magura (Kalu Ganga) | 1.76 | 🟢 Normal | -0.102 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-10 18:04:57 | Thanthirimale (Malwathu Oya) | 6.75 | 🟡 Alert | 0.087 | 🔺 Rising |
| 2026-12-11 03:05:23 | Manampitiya (Mahaweli Ganga) | 4.15 | 🟡 Alert | -0.037 |  |
| 2026-12-11 03:09:18 | Nagalagam Street (Kelani Ganga) | 0.82 | 🟢 Normal | 0.138 | 🔺 Rising |
| 2026-12-11 03:10:52 | Putupaula (Kalu Ganga) | 0.70 | 🟢 Normal | 0.125 | 🔺 Rising |
| 2026-12-11 03:09:51 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.31 | 🟢 Normal | 0.079 | 🔺 Rising |
| 2026-12-11 03:00:56 | Glencourse (Kelani Ganga) | 10.20 | 🟢 Normal | 0.051 | 🔺 Rising |
| 2026-12-11 03:03:32 | Thalgahagoda (Nilwala Ganga) | 1.08 | 🟢 Normal | 0.032 | 🔺 Rising |
| 2026-12-11 03:00:58 | Moraketiya (Walawe Ganga) | 1.74 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-11 03:01:58 | Kithulgala (Kelani Ganga) | 1.82 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-11 03:12:52 | Baddegama (Gin Ganga) | 1.32 | 🟢 Normal | 0.018 | 🔺 Rising |
| 2026-12-11 03:04:55 | Hanwella (Kelani Ganga) | 1.85 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-11 03:02:13 | Wellawaya (Kirindi Oya) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-11 02:32:37 | Nawalapitiya (Mahaweli Ganga) | 1.35 | 🟢 Normal | 0.000 |  |
| 2026-12-11 02:02:13 | Yaka Wewa (Ma Oya) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-11 02:02:57 | Deraniyagala (Kelani Ganga) | 0.63 | 🟢 Normal | 0.000 |  |
| 2026-12-11 03:02:07 | Padiyathalawa (Maduru Oya) | 1.40 | 🟢 Normal | 0.000 |  |
| 2026-12-11 03:05:30 | Katharagama (Menik Ganga) | 1.50 | 🟢 Normal | 0.000 |  |
| 2026-12-11 03:02:22 | Thawalama (Gin Ganga) | 1.64 | 🟢 Normal | 0.000 |  |
| 2026-12-11 03:05:39 | Thanamalwila (Kirindi Oya) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-12-11 03:10:46 | Pitabeddara (Nilwala Ganga) | 1.17 | 🟢 Normal | -0.003 |  |
| 2026-12-11 03:03:15 | Kuda Oya (Kirindi Oya) | 1.70 | 🟢 Normal | -0.005 |  |
| 2026-12-11 03:15:32 | Holombuwa (Kelani Ganga) | 0.95 | 🟢 Normal | -0.009 |  |
| 2026-12-11 03:04:42 | Norwood (Kelani Ganga) | 0.86 | 🟢 Normal | -0.010 |  |
| 2026-12-11 03:04:44 | Thaldena (Mahaweli Ganga) | 1.17 | 🟢 Normal | -0.010 |  |
| 2026-12-11 03:04:32 | Urawa (Nilwala Ganga) | 0.83 | 🟢 Normal | -0.010 |  |
| 2026-12-11 03:25:39 | Dunamale (Aththanagalu Oya) | 1.56 | 🟢 Normal | -0.016 |  |
| 2026-12-11 03:05:45 | Giriulla (Maha Oya) | 2.26 | 🟢 Normal | -0.019 |  |
| 2026-12-11 03:03:54 | Siyambalanduwa (Heda Oya) | 1.25 | 🟢 Normal | -0.019 |  |
| 2026-12-11 03:04:47 | Panadugama (Nilwala Ganga) | 3.75 | 🟢 Normal | -0.020 |  |
| 2026-12-11 03:01:02 | Nakkala (Kumbukkan Oya) | 1.80 | 🟢 Normal | -0.020 |  |
| 2026-12-11 03:02:21 | Ellagawa (Kalu Ganga) | 5.18 | 🟢 Normal | -0.020 |  |
| 2026-12-11 03:04:00 | Rathnapura (Kalu Ganga) | 1.61 | 🟢 Normal | -0.023 |  |
| 2026-12-11 03:04:31 | Badalgama (Maha Oya) | 3.42 | 🟢 Normal | -0.029 |  |
| 2026-12-11 03:05:37 | Peradeniya (Mahaweli Ganga) | 3.00 | 🟢 Normal | -0.046 |  |
| 2026-12-10 18:06:31 | Galgamuwa (Mee Oya) | 2.40 | 🟢 Normal | -0.057 |  |
| 2026-12-11 03:14:26 | Moragaswewa (Deduru Oya) | 4.06 | 🟢 Normal | -0.100 |  |
| 2026-12-11 03:16:31 | Magura (Kalu Ganga) | 1.73 | 🟢 Normal | -0.102 |  |
| 2026-12-11 03:26:23 | Horowpothana (Yan Oya) | 3.05 | 🟢 Normal | -0.152 |  |
| 2026-12-10 13:04:00 | Weraganthota (Mahaweli Ganga) | 1.22 | 🟢 Normal | -0.203 |  |

## River Water Level Charts by Station

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)