# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--11--30_11:36:55-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **329,708 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Thalgahagoda — Alert; 🟡 Panadugama — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **39** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-11-30 11:36:55 | Pitabeddara (Nilwala Ganga) | 1.78 | 🟢 Normal | -0.038 |  |
| 2026-11-30 11:20:52 | Thalgahagoda (Nilwala Ganga) | 1.45 | 🟡 Alert | 0.000 |  |
| 2026-11-30 11:16:16 | Dunamale (Aththanagalu Oya) | 2.34 | 🟢 Normal | 0.000 |  |
| 2026-11-30 11:12:18 | Magura (Kalu Ganga) | 2.17 | 🟢 Normal | -0.037 |  |
| 2026-11-30 11:11:26 | Baddegama (Gin Ganga) | 2.16 | 🟢 Normal | -0.019 |  |
| 2026-11-30 11:09:25 | Peradeniya (Mahaweli Ganga) | 2.40 | 🟢 Normal | -0.075 |  |
| 2026-11-30 11:06:44 | Holombuwa (Kelani Ganga) | 0.80 | 🟢 Normal | -0.010 |  |
| 2026-11-30 11:05:37 | Weraganthota (Mahaweli Ganga) | -2.02 | 🟢 Normal | 0.000 |  |
| 2026-11-30 11:05:33 | Siyambalanduwa (Heda Oya) | 0.61 | 🟢 Normal | 0.000 |  |
| 2026-11-30 11:05:30 | Badalgama (Maha Oya) | 2.84 | 🟢 Normal | 0.000 |  |
| 2026-11-30 11:05:10 | Norwood (Kelani Ganga) | 0.84 | 🟢 Normal | 0.000 |  |
| 2026-11-30 11:05:09 | Rathnapura (Kalu Ganga) | 2.41 | 🟢 Normal | -0.087 |  |
| 2026-11-30 11:04:59 | Thanamalwila (Kirindi Oya) | 1.49 | 🟢 Normal | 0.000 |  |
| 2026-11-30 11:04:35 | Putupaula (Kalu Ganga) | 1.12 | 🟢 Normal | -0.030 |  |
| 2026-11-30 11:04:29 | Urawa (Nilwala Ganga) | 1.15 | 🟢 Normal | -0.020 |  |
| 2026-11-30 11:04:29 | Ellagawa (Kalu Ganga) | 6.28 | 🟢 Normal | -0.020 |  |
| 2026-11-30 11:04:19 | Manampitiya (Mahaweli Ganga) | 0.81 | 🟢 Normal | -0.022 |  |
| 2026-11-30 11:04:15 | Glencourse (Kelani Ganga) | 9.97 | 🟢 Normal | -0.084 |  |
| 2026-11-30 11:04:03 | Thawalama (Gin Ganga) | 1.98 | 🟢 Normal | -0.041 |  |
| 2026-11-30 11:04:01 | Kithulgala (Kelani Ganga) | 1.48 | 🟢 Normal | 0.145 | 🔺 Rising |
| 2026-11-30 11:03:59 | Moragaswewa (Deduru Oya) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-11-30 11:03:43 | Nagalagam Street (Kelani Ganga) | 0.29 | 🟢 Normal | -0.044 |  |
| 2026-11-30 11:03:17 | Katharagama (Menik Ganga) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-11-30 11:03:13 | Hanwella (Kelani Ganga) | 1.99 | 🟢 Normal | -0.010 |  |
| 2026-11-30 11:03:11 | Giriulla (Maha Oya) | 1.57 | 🟢 Normal | 0.000 |  |
| 2026-11-30 11:03:06 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-11-30 11:02:52 | Yaka Wewa (Ma Oya) | 0.49 | 🟢 Normal | 0.000 |  |
| 2026-11-30 11:02:46 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.88 | 🟢 Normal | -4.364 |  |
| 2026-11-30 11:02:20 | Galgamuwa (Mee Oya) | 0.19 | 🟢 Normal | 0.000 |  |
| 2026-11-30 11:02:18 | Thaldena (Mahaweli Ganga) | 0.44 | 🟢 Normal | -0.042 |  |
| 2026-11-30 11:02:13 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.92 | 🟢 Normal | -4.364 |  |
| 2026-11-30 11:02:07 | Deraniyagala (Kelani Ganga) | 0.67 | 🟢 Normal | -0.010 |  |
| 2026-11-30 11:01:52 | Wellawaya (Kirindi Oya) | 1.34 | 🟢 Normal | 0.000 |  |
| 2026-11-30 11:01:43 | Padiyathalawa (Maduru Oya) | 0.45 | 🟢 Normal | 0.000 |  |
| 2026-11-30 11:01:18 | Kuda Oya (Kirindi Oya) | 1.73 | 🟢 Normal | -0.010 |  |
| 2026-11-30 11:01:15 | Thanthirimale (Malwathu Oya) | 1.25 | 🟢 Normal | -0.010 |  |
| 2026-11-30 11:01:09 | Nawalapitiya (Mahaweli Ganga) | 1.20 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-11-30 11:00:34 | Horowpothana (Yan Oya) | 2.09 | 🟢 Normal | -0.021 |  |
| 2026-11-30 11:00:08 | Nakkala (Kumbukkan Oya) | 0.85 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-11-30 11:20:52 | Thalgahagoda (Nilwala Ganga) | 1.45 | 🟡 Alert | 0.000 |  |
| 2026-11-30 10:03:28 | Panadugama (Nilwala Ganga) | 5.84 | 🟡 Alert | -0.048 |  |
| 2026-11-30 11:04:01 | Kithulgala (Kelani Ganga) | 1.48 | 🟢 Normal | 0.145 | 🔺 Rising |
| 2026-11-30 11:03:06 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-11-30 11:01:09 | Nawalapitiya (Mahaweli Ganga) | 1.20 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-11-30 11:05:37 | Weraganthota (Mahaweli Ganga) | -2.02 | 🟢 Normal | 0.000 |  |
| 2026-11-30 11:01:52 | Wellawaya (Kirindi Oya) | 1.34 | 🟢 Normal | 0.000 |  |
| 2026-11-30 11:00:08 | Nakkala (Kumbukkan Oya) | 0.85 | 🟢 Normal | 0.000 |  |
| 2026-11-30 11:03:59 | Moragaswewa (Deduru Oya) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-11-30 11:02:52 | Yaka Wewa (Ma Oya) | 0.49 | 🟢 Normal | 0.000 |  |
| 2026-11-30 11:03:11 | Giriulla (Maha Oya) | 1.57 | 🟢 Normal | 0.000 |  |
| 2026-11-30 11:02:20 | Galgamuwa (Mee Oya) | 0.19 | 🟢 Normal | 0.000 |  |
| 2026-11-30 11:05:10 | Norwood (Kelani Ganga) | 0.84 | 🟢 Normal | 0.000 |  |
| 2026-11-30 11:01:43 | Padiyathalawa (Maduru Oya) | 0.45 | 🟢 Normal | 0.000 |  |
| 2026-11-30 11:05:33 | Siyambalanduwa (Heda Oya) | 0.61 | 🟢 Normal | 0.000 |  |
| 2026-11-30 11:16:16 | Dunamale (Aththanagalu Oya) | 2.34 | 🟢 Normal | 0.000 |  |
| 2026-11-30 11:03:17 | Katharagama (Menik Ganga) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-11-30 11:05:30 | Badalgama (Maha Oya) | 2.84 | 🟢 Normal | 0.000 |  |
| 2026-11-30 11:04:59 | Thanamalwila (Kirindi Oya) | 1.49 | 🟢 Normal | 0.000 |  |
| 2026-11-30 11:01:15 | Thanthirimale (Malwathu Oya) | 1.25 | 🟢 Normal | -0.010 |  |
| 2026-11-30 11:03:13 | Hanwella (Kelani Ganga) | 1.99 | 🟢 Normal | -0.010 |  |
| 2026-11-30 11:01:18 | Kuda Oya (Kirindi Oya) | 1.73 | 🟢 Normal | -0.010 |  |
| 2026-11-30 11:02:07 | Deraniyagala (Kelani Ganga) | 0.67 | 🟢 Normal | -0.010 |  |
| 2026-11-30 11:06:44 | Holombuwa (Kelani Ganga) | 0.80 | 🟢 Normal | -0.010 |  |
| 2026-11-30 11:11:26 | Baddegama (Gin Ganga) | 2.16 | 🟢 Normal | -0.019 |  |
| 2026-11-30 11:04:29 | Ellagawa (Kalu Ganga) | 6.28 | 🟢 Normal | -0.020 |  |
| 2026-11-30 11:04:29 | Urawa (Nilwala Ganga) | 1.15 | 🟢 Normal | -0.020 |  |
| 2026-11-30 11:00:34 | Horowpothana (Yan Oya) | 2.09 | 🟢 Normal | -0.021 |  |
| 2026-11-30 11:04:19 | Manampitiya (Mahaweli Ganga) | 0.81 | 🟢 Normal | -0.022 |  |
| 2026-11-30 11:04:35 | Putupaula (Kalu Ganga) | 1.12 | 🟢 Normal | -0.030 |  |
| 2026-11-30 11:12:18 | Magura (Kalu Ganga) | 2.17 | 🟢 Normal | -0.037 |  |
| 2026-11-30 11:36:55 | Pitabeddara (Nilwala Ganga) | 1.78 | 🟢 Normal | -0.038 |  |
| 2026-11-30 11:04:03 | Thawalama (Gin Ganga) | 1.98 | 🟢 Normal | -0.041 |  |
| 2026-11-30 11:02:18 | Thaldena (Mahaweli Ganga) | 0.44 | 🟢 Normal | -0.042 |  |
| 2026-11-30 11:03:43 | Nagalagam Street (Kelani Ganga) | 0.29 | 🟢 Normal | -0.044 |  |
| 2026-11-30 11:09:25 | Peradeniya (Mahaweli Ganga) | 2.40 | 🟢 Normal | -0.075 |  |
| 2026-11-30 11:04:15 | Glencourse (Kelani Ganga) | 9.97 | 🟢 Normal | -0.084 |  |
| 2026-11-30 11:05:09 | Rathnapura (Kalu Ganga) | 2.41 | 🟢 Normal | -0.087 |  |
| 2026-11-30 11:02:46 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.88 | 🟢 Normal | -4.364 |  |

## River Water Level Charts by Station

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)