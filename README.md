# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--11_05:03:17-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **339,282 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Thanthirimale — Alert; 🟡 Manampitiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **20** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-11 05:03:17 | Hanwella (Kelani Ganga) | 1.90 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-11 05:03:07 | Padiyathalawa (Maduru Oya) | 1.40 | 🟢 Normal | 0.000 |  |
| 2026-12-11 05:03:03 | Dunamale (Aththanagalu Oya) | 1.56 | 🟢 Normal | 0.000 |  |
| 2026-12-11 05:02:55 | Deraniyagala (Kelani Ganga) | 0.61 | 🟢 Normal | -0.818 |  |
| 2026-12-11 05:02:32 | Manampitiya (Mahaweli Ganga) | 4.12 | 🟡 Alert | -0.015 |  |
| 2026-12-11 05:02:30 | Glencourse (Kelani Ganga) | 10.10 | 🟢 Normal | -0.108 |  |
| 2026-12-11 05:02:14 | Yaka Wewa (Ma Oya) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-11 05:02:11 | Deraniyagala (Kelani Ganga) | 0.62 | 🟢 Normal | -0.818 |  |
| 2026-12-11 05:02:08 | Siyambalanduwa (Heda Oya) | 1.24 | 🟢 Normal | -0.010 |  |
| 2026-12-11 05:02:04 | Wellawaya (Kirindi Oya) | 1.16 | 🟢 Normal | 0.013 | 🔺 Rising |
| 2026-12-11 05:01:47 | Thawalama (Gin Ganga) | 1.61 | 🟢 Normal | -0.011 |  |
| 2026-12-11 05:01:33 | Ellagawa (Kalu Ganga) | 5.17 | 🟢 Normal | -0.010 |  |
| 2026-12-11 05:00:56 | Nakkala (Kumbukkan Oya) | 1.76 | 🟢 Normal | -18.000 |  |
| 2026-12-11 05:00:54 | Nakkala (Kumbukkan Oya) | 1.77 | 🟢 Normal | -18.000 |  |
| 2026-12-11 05:00:16 | Peradeniya (Mahaweli Ganga) | 2.92 | 🟢 Normal | -0.040 |  |
| 2026-12-11 05:00:11 | Thalgahagoda (Nilwala Ganga) | 1.09 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-11 04:56:37 | Magura (Kalu Ganga) | 1.70 | 🟢 Normal | -0.018 |  |
| 2026-12-11 04:36:13 | Nawalapitiya (Mahaweli Ganga) | 1.33 | 🟢 Normal | -0.010 |  |
| 2026-12-11 04:31:15 | Thalgahagoda (Nilwala Ganga) | 1.08 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-11 04:25:54 | Putupaula (Kalu Ganga) | 0.82 | 🟢 Normal | 0.096 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-10 18:04:57 | Thanthirimale (Malwathu Oya) | 6.75 | 🟡 Alert | 0.087 | 🔺 Rising |
| 2026-12-11 05:02:32 | Manampitiya (Mahaweli Ganga) | 4.12 | 🟡 Alert | -0.015 |  |
| 2026-12-11 04:25:54 | Putupaula (Kalu Ganga) | 0.82 | 🟢 Normal | 0.096 | 🔺 Rising |
| 2026-12-11 03:09:51 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.31 | 🟢 Normal | 0.079 | 🔺 Rising |
| 2026-12-11 04:13:13 | Baddegama (Gin Ganga) | 1.35 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-11 05:03:17 | Hanwella (Kelani Ganga) | 1.90 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-11 05:00:11 | Thalgahagoda (Nilwala Ganga) | 1.09 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-11 05:02:04 | Wellawaya (Kirindi Oya) | 1.16 | 🟢 Normal | 0.013 | 🔺 Rising |
| 2026-12-11 04:06:00 | Kuda Oya (Kirindi Oya) | 1.71 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-11 05:02:14 | Yaka Wewa (Ma Oya) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-11 05:03:07 | Padiyathalawa (Maduru Oya) | 1.40 | 🟢 Normal | 0.000 |  |
| 2026-12-11 05:03:03 | Dunamale (Aththanagalu Oya) | 1.56 | 🟢 Normal | 0.000 |  |
| 2026-12-11 04:06:22 | Katharagama (Menik Ganga) | 1.50 | 🟢 Normal | 0.000 |  |
| 2026-12-11 03:05:39 | Thanamalwila (Kirindi Oya) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-12-11 03:10:46 | Pitabeddara (Nilwala Ganga) | 1.17 | 🟢 Normal | -0.003 |  |
| 2026-12-11 04:08:59 | Rathnapura (Kalu Ganga) | 1.60 | 🟢 Normal | -0.009 |  |
| 2026-12-11 04:36:13 | Nawalapitiya (Mahaweli Ganga) | 1.33 | 🟢 Normal | -0.010 |  |
| 2026-12-11 04:02:05 | Moraketiya (Walawe Ganga) | 1.73 | 🟢 Normal | -0.010 |  |
| 2026-12-11 03:04:32 | Urawa (Nilwala Ganga) | 0.83 | 🟢 Normal | -0.010 |  |
| 2026-12-11 05:02:08 | Siyambalanduwa (Heda Oya) | 1.24 | 🟢 Normal | -0.010 |  |
| 2026-12-11 05:01:33 | Ellagawa (Kalu Ganga) | 5.17 | 🟢 Normal | -0.010 |  |
| 2026-12-11 04:04:32 | Thaldena (Mahaweli Ganga) | 1.16 | 🟢 Normal | -0.010 |  |
| 2026-12-11 04:02:49 | Norwood (Kelani Ganga) | 0.85 | 🟢 Normal | -0.010 |  |
| 2026-12-11 05:01:47 | Thawalama (Gin Ganga) | 1.61 | 🟢 Normal | -0.011 |  |
| 2026-12-11 04:56:37 | Magura (Kalu Ganga) | 1.70 | 🟢 Normal | -0.018 |  |
| 2026-12-11 04:01:20 | Panadugama (Nilwala Ganga) | 3.73 | 🟢 Normal | -0.021 |  |
| 2026-12-11 04:01:06 | Badalgama (Maha Oya) | 3.39 | 🟢 Normal | -0.032 |  |
| 2026-12-11 05:00:16 | Peradeniya (Mahaweli Ganga) | 2.92 | 🟢 Normal | -0.040 |  |
| 2026-12-11 04:03:09 | Giriulla (Maha Oya) | 2.22 | 🟢 Normal | -0.042 |  |
| 2026-12-11 04:08:19 | Horowpothana (Yan Oya) | 3.02 | 🟢 Normal | -0.043 |  |
| 2026-12-10 18:06:31 | Galgamuwa (Mee Oya) | 2.40 | 🟢 Normal | -0.057 |  |
| 2026-12-11 04:11:12 | Nagalagam Street (Kelani Ganga) | 0.76 | 🟢 Normal | -0.059 |  |
| 2026-12-11 05:02:30 | Glencourse (Kelani Ganga) | 10.10 | 🟢 Normal | -0.108 |  |
| 2026-12-11 04:06:01 | Kithulgala (Kelani Ganga) | 1.68 | 🟢 Normal | -0.131 |  |
| 2026-12-11 04:02:37 | Moragaswewa (Deduru Oya) | 3.92 | 🟢 Normal | -0.174 |  |
| 2026-12-10 13:04:00 | Weraganthota (Mahaweli Ganga) | 1.22 | 🟢 Normal | -0.203 |  |
| 2026-12-11 05:02:55 | Deraniyagala (Kelani Ganga) | 0.61 | 🟢 Normal | -0.818 |  |
| 2026-12-11 04:13:06 | Holombuwa (Kelani Ganga) | 0.93 | 🟢 Normal | -2.705 |  |
| 2026-12-11 05:00:56 | Nakkala (Kumbukkan Oya) | 1.76 | 🟢 Normal | -18.000 |  |

## River Water Level Charts by Station

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)