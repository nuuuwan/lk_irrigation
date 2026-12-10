# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--11_04:31:15-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **339,264 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Thanthirimale — Alert; 🟡 Manampitiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **29** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-11 04:31:15 | Thalgahagoda (Nilwala Ganga) | 1.08 | 🟢 Normal | -0.041 |  |
| 2026-12-11 04:25:54 | Putupaula (Kalu Ganga) | 0.82 | 🟢 Normal | 0.096 | 🔺 Rising |
| 2026-12-11 04:16:47 | Wellawaya (Kirindi Oya) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-11 04:13:13 | Baddegama (Gin Ganga) | 1.35 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-11 04:13:06 | Holombuwa (Kelani Ganga) | 0.93 | 🟢 Normal | -2.705 |  |
| 2026-12-11 04:11:12 | Nagalagam Street (Kelani Ganga) | 0.76 | 🟢 Normal | -0.059 |  |
| 2026-12-11 04:08:59 | Rathnapura (Kalu Ganga) | 1.60 | 🟢 Normal | -0.009 |  |
| 2026-12-11 04:08:19 | Horowpothana (Yan Oya) | 3.02 | 🟢 Normal | -0.043 |  |
| 2026-12-11 04:06:22 | Katharagama (Menik Ganga) | 1.50 | 🟢 Normal | 0.000 |  |
| 2026-12-11 04:06:20 | Hanwella (Kelani Ganga) | 1.88 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-11 04:06:01 | Kithulgala (Kelani Ganga) | 1.68 | 🟢 Normal | -0.131 |  |
| 2026-12-11 04:06:00 | Kuda Oya (Kirindi Oya) | 1.71 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-11 04:05:02 | Thawalama (Gin Ganga) | 1.62 | 🟢 Normal | -0.019 |  |
| 2026-12-11 04:04:38 | Dunamale (Aththanagalu Oya) | 1.56 | 🟢 Normal | 0.000 |  |
| 2026-12-11 04:04:32 | Thaldena (Mahaweli Ganga) | 1.16 | 🟢 Normal | -0.010 |  |
| 2026-12-11 04:03:09 | Giriulla (Maha Oya) | 2.22 | 🟢 Normal | -0.042 |  |
| 2026-12-11 04:02:49 | Norwood (Kelani Ganga) | 0.85 | 🟢 Normal | -0.010 |  |
| 2026-12-11 04:02:37 | Moragaswewa (Deduru Oya) | 3.92 | 🟢 Normal | -0.174 |  |
| 2026-12-11 04:02:36 | Padiyathalawa (Maduru Oya) | 1.40 | 🟢 Normal | 0.000 |  |
| 2026-12-11 04:02:19 | Thalgahagoda (Nilwala Ganga) | 1.10 | 🟢 Normal | -0.041 |  |
| 2026-12-11 04:02:05 | Moraketiya (Walawe Ganga) | 1.73 | 🟢 Normal | -0.010 |  |
| 2026-12-11 04:01:53 | Yaka Wewa (Ma Oya) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-11 04:01:47 | Siyambalanduwa (Heda Oya) | 1.25 | 🟢 Normal | 0.000 |  |
| 2026-12-11 04:01:34 | Holombuwa (Kelani Ganga) | 1.45 | 🟢 Normal | -2.705 |  |
| 2026-12-11 04:01:20 | Panadugama (Nilwala Ganga) | 3.73 | 🟢 Normal | -0.021 |  |
| 2026-12-11 04:01:19 | Glencourse (Kelani Ganga) | 10.21 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-11 04:01:19 | Ellagawa (Kalu Ganga) | 5.18 | 🟢 Normal | 0.000 |  |
| 2026-12-11 04:01:06 | Badalgama (Maha Oya) | 3.39 | 🟢 Normal | -0.032 |  |
| 2026-12-11 04:01:00 | Peradeniya (Mahaweli Ganga) | 2.96 | 🟢 Normal | -0.043 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-10 18:04:57 | Thanthirimale (Malwathu Oya) | 6.75 | 🟡 Alert | 0.087 | 🔺 Rising |
| 2026-12-11 03:05:23 | Manampitiya (Mahaweli Ganga) | 4.15 | 🟡 Alert | -0.037 |  |
| 2026-12-11 04:25:54 | Putupaula (Kalu Ganga) | 0.82 | 🟢 Normal | 0.096 | 🔺 Rising |
| 2026-12-11 03:09:51 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.31 | 🟢 Normal | 0.079 | 🔺 Rising |
| 2026-12-11 04:13:13 | Baddegama (Gin Ganga) | 1.35 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-11 04:06:20 | Hanwella (Kelani Ganga) | 1.88 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-11 04:01:19 | Glencourse (Kelani Ganga) | 10.21 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-11 04:06:00 | Kuda Oya (Kirindi Oya) | 1.71 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-11 04:16:47 | Wellawaya (Kirindi Oya) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-11 02:32:37 | Nawalapitiya (Mahaweli Ganga) | 1.35 | 🟢 Normal | 0.000 |  |
| 2026-12-11 04:01:53 | Yaka Wewa (Ma Oya) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-11 02:02:57 | Deraniyagala (Kelani Ganga) | 0.63 | 🟢 Normal | 0.000 |  |
| 2026-12-11 04:01:19 | Ellagawa (Kalu Ganga) | 5.18 | 🟢 Normal | 0.000 |  |
| 2026-12-11 04:02:36 | Padiyathalawa (Maduru Oya) | 1.40 | 🟢 Normal | 0.000 |  |
| 2026-12-11 04:01:47 | Siyambalanduwa (Heda Oya) | 1.25 | 🟢 Normal | 0.000 |  |
| 2026-12-11 04:04:38 | Dunamale (Aththanagalu Oya) | 1.56 | 🟢 Normal | 0.000 |  |
| 2026-12-11 04:06:22 | Katharagama (Menik Ganga) | 1.50 | 🟢 Normal | 0.000 |  |
| 2026-12-11 03:05:39 | Thanamalwila (Kirindi Oya) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-12-11 03:10:46 | Pitabeddara (Nilwala Ganga) | 1.17 | 🟢 Normal | -0.003 |  |
| 2026-12-11 04:08:59 | Rathnapura (Kalu Ganga) | 1.60 | 🟢 Normal | -0.009 |  |
| 2026-12-11 04:02:05 | Moraketiya (Walawe Ganga) | 1.73 | 🟢 Normal | -0.010 |  |
| 2026-12-11 03:04:32 | Urawa (Nilwala Ganga) | 0.83 | 🟢 Normal | -0.010 |  |
| 2026-12-11 04:04:32 | Thaldena (Mahaweli Ganga) | 1.16 | 🟢 Normal | -0.010 |  |
| 2026-12-11 04:02:49 | Norwood (Kelani Ganga) | 0.85 | 🟢 Normal | -0.010 |  |
| 2026-12-11 04:05:02 | Thawalama (Gin Ganga) | 1.62 | 🟢 Normal | -0.019 |  |
| 2026-12-11 03:01:02 | Nakkala (Kumbukkan Oya) | 1.80 | 🟢 Normal | -0.020 |  |
| 2026-12-11 04:01:20 | Panadugama (Nilwala Ganga) | 3.73 | 🟢 Normal | -0.021 |  |
| 2026-12-11 04:01:06 | Badalgama (Maha Oya) | 3.39 | 🟢 Normal | -0.032 |  |
| 2026-12-11 04:31:15 | Thalgahagoda (Nilwala Ganga) | 1.08 | 🟢 Normal | -0.041 |  |
| 2026-12-11 04:03:09 | Giriulla (Maha Oya) | 2.22 | 🟢 Normal | -0.042 |  |
| 2026-12-11 04:08:19 | Horowpothana (Yan Oya) | 3.02 | 🟢 Normal | -0.043 |  |
| 2026-12-11 04:01:00 | Peradeniya (Mahaweli Ganga) | 2.96 | 🟢 Normal | -0.043 |  |
| 2026-12-10 18:06:31 | Galgamuwa (Mee Oya) | 2.40 | 🟢 Normal | -0.057 |  |
| 2026-12-11 04:11:12 | Nagalagam Street (Kelani Ganga) | 0.76 | 🟢 Normal | -0.059 |  |
| 2026-12-11 03:16:31 | Magura (Kalu Ganga) | 1.73 | 🟢 Normal | -0.102 |  |
| 2026-12-11 04:06:01 | Kithulgala (Kelani Ganga) | 1.68 | 🟢 Normal | -0.131 |  |
| 2026-12-11 04:02:37 | Moragaswewa (Deduru Oya) | 3.92 | 🟢 Normal | -0.174 |  |
| 2026-12-10 13:04:00 | Weraganthota (Mahaweli Ganga) | 1.22 | 🟢 Normal | -0.203 |  |
| 2026-12-11 04:13:06 | Holombuwa (Kelani Ganga) | 0.93 | 🟢 Normal | -2.705 |  |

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

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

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

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)