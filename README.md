# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--11--30_18:21:39-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **329,980 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Thalgahagoda — Alert; 🟡 Panadugama — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **40** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-11-30 18:21:39 | Panadugama (Nilwala Ganga) | 5.40 | 🟡 Alert | -0.060 |  |
| 2026-11-30 18:21:17 | Norwood (Kelani Ganga) | 0.81 | 🟢 Normal | 0.000 |  |
| 2026-11-30 18:16:27 | Norwood (Kelani Ganga) | 0.81 | 🟢 Normal | 0.000 |  |
| 2026-11-30 18:13:46 | Urawa (Nilwala Ganga) | 1.08 | 🟢 Normal | -0.009 |  |
| 2026-11-30 18:11:28 | Baddegama (Gin Ganga) | 1.90 | 🟢 Normal | -0.028 |  |
| 2026-11-30 18:07:29 | Magura (Kalu Ganga) | 1.84 | 🟢 Normal | 0.177 | 🔺 Rising |
| 2026-11-30 18:06:38 | Peradeniya (Mahaweli Ganga) | 2.40 | 🟢 Normal | 0.000 |  |
| 2026-11-30 18:06:28 | Dunamale (Aththanagalu Oya) | 2.25 | 🟢 Normal | -0.019 |  |
| 2026-11-30 18:06:15 | Galgamuwa (Mee Oya) | 0.17 | 🟢 Normal | 0.000 |  |
| 2026-11-30 18:05:12 | Thanamalwila (Kirindi Oya) | 1.40 | 🟢 Normal | -0.029 |  |
| 2026-11-30 18:04:21 | Ellagawa (Kalu Ganga) | 5.88 | 🟢 Normal | -0.063 |  |
| 2026-11-30 18:04:09 | Holombuwa (Kelani Ganga) | 0.75 | 🟢 Normal | -0.020 |  |
| 2026-11-30 18:03:44 | Glencourse (Kelani Ganga) | 9.78 | 🟢 Normal | -0.071 |  |
| 2026-11-30 18:03:34 | Thalgahagoda (Nilwala Ganga) | 1.45 | 🟡 Alert | 0.000 |  |
| 2026-11-30 18:03:24 | Katharagama (Menik Ganga) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-11-30 18:03:18 | Rathnapura (Kalu Ganga) | 2.05 | 🟢 Normal | -0.051 |  |
| 2026-11-30 18:03:06 | Manampitiya (Mahaweli Ganga) | 1.09 | 🟢 Normal | 0.042 | 🔺 Rising |
| 2026-11-30 18:02:55 | Giriulla (Maha Oya) | 1.51 | 🟢 Normal | -0.010 |  |
| 2026-11-30 18:02:47 | Horowpothana (Yan Oya) | 1.98 | 🟢 Normal | -0.019 |  |
| 2026-11-30 18:02:47 | Yaka Wewa (Ma Oya) | 0.48 | 🟢 Normal | -0.010 |  |
| 2026-11-30 18:02:34 | Hanwella (Kelani Ganga) | 1.78 | 🟢 Normal | -0.020 |  |
| 2026-11-30 18:02:30 | Wellawaya (Kirindi Oya) | 1.18 | 🟢 Normal | 0.000 |  |
| 2026-11-30 18:02:26 | Moragaswewa (Deduru Oya) | 1.11 | 🟢 Normal | 0.000 |  |
| 2026-11-30 18:02:23 | Thawalama (Gin Ganga) | 2.28 | 🟢 Normal | 0.297 | 🔺 Rising |
| 2026-11-30 18:02:18 | Kuda Oya (Kirindi Oya) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-11-30 18:02:16 | Badalgama (Maha Oya) | 2.81 | 🟢 Normal | -0.011 |  |
| 2026-11-30 18:02:16 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.59 | 🟢 Normal | -0.030 |  |
| 2026-11-30 18:02:11 | Deraniyagala (Kelani Ganga) | 0.64 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-11-30 18:02:09 | Nawalapitiya (Mahaweli Ganga) | 1.19 | 🟢 Normal | 0.000 |  |
| 2026-11-30 18:02:00 | Kithulgala (Kelani Ganga) | 1.69 | 🟢 Normal | -0.091 |  |
| 2026-11-30 18:01:43 | Pitabeddara (Nilwala Ganga) | 1.54 | 🟢 Normal | -0.030 |  |
| 2026-11-30 18:01:38 | Putupaula (Kalu Ganga) | 1.13 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-11-30 18:01:29 | Nagalagam Street (Kelani Ganga) | 0.61 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-11-30 18:01:27 | Thaldena (Mahaweli Ganga) | 0.47 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-11-30 18:00:44 | Thanthirimale (Malwathu Oya) | 1.21 | 🟢 Normal | -0.010 |  |
| 2026-11-30 18:00:37 | Nakkala (Kumbukkan Oya) | 0.84 | 🟢 Normal | 0.000 |  |
| 2026-11-30 18:00:23 | Siyambalanduwa (Heda Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-11-30 18:00:22 | Padiyathalawa (Maduru Oya) | 0.43 | 🟢 Normal | 0.000 |  |
| 2026-11-30 18:00:21 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-11-30 18:00:20 | Weraganthota (Mahaweli Ganga) | -2.35 | 🟢 Normal | 0.136 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-11-30 18:03:34 | Thalgahagoda (Nilwala Ganga) | 1.45 | 🟡 Alert | 0.000 |  |
| 2026-11-30 18:21:39 | Panadugama (Nilwala Ganga) | 5.40 | 🟡 Alert | -0.060 |  |
| 2026-11-30 18:02:23 | Thawalama (Gin Ganga) | 2.28 | 🟢 Normal | 0.297 | 🔺 Rising |
| 2026-11-30 18:07:29 | Magura (Kalu Ganga) | 1.84 | 🟢 Normal | 0.177 | 🔺 Rising |
| 2026-11-30 18:00:20 | Weraganthota (Mahaweli Ganga) | -2.35 | 🟢 Normal | 0.136 | 🔺 Rising |
| 2026-11-30 18:03:06 | Manampitiya (Mahaweli Ganga) | 1.09 | 🟢 Normal | 0.042 | 🔺 Rising |
| 2026-11-30 18:01:29 | Nagalagam Street (Kelani Ganga) | 0.61 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-11-30 18:02:11 | Deraniyagala (Kelani Ganga) | 0.64 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-11-30 18:01:27 | Thaldena (Mahaweli Ganga) | 0.47 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-11-30 18:01:38 | Putupaula (Kalu Ganga) | 1.13 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-11-30 18:02:30 | Wellawaya (Kirindi Oya) | 1.18 | 🟢 Normal | 0.000 |  |
| 2026-11-30 18:00:37 | Nakkala (Kumbukkan Oya) | 0.84 | 🟢 Normal | 0.000 |  |
| 2026-11-30 18:02:26 | Moragaswewa (Deduru Oya) | 1.11 | 🟢 Normal | 0.000 |  |
| 2026-11-30 18:02:09 | Nawalapitiya (Mahaweli Ganga) | 1.19 | 🟢 Normal | 0.000 |  |
| 2026-11-30 18:06:15 | Galgamuwa (Mee Oya) | 0.17 | 🟢 Normal | 0.000 |  |
| 2026-11-30 18:21:17 | Norwood (Kelani Ganga) | 0.81 | 🟢 Normal | 0.000 |  |
| 2026-11-30 18:00:22 | Padiyathalawa (Maduru Oya) | 0.43 | 🟢 Normal | 0.000 |  |
| 2026-11-30 18:00:21 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-11-30 18:00:23 | Siyambalanduwa (Heda Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-11-30 18:03:24 | Katharagama (Menik Ganga) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-11-30 18:06:38 | Peradeniya (Mahaweli Ganga) | 2.40 | 🟢 Normal | 0.000 |  |
| 2026-11-30 18:02:18 | Kuda Oya (Kirindi Oya) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-11-30 18:13:46 | Urawa (Nilwala Ganga) | 1.08 | 🟢 Normal | -0.009 |  |
| 2026-11-30 18:02:55 | Giriulla (Maha Oya) | 1.51 | 🟢 Normal | -0.010 |  |
| 2026-11-30 18:02:47 | Yaka Wewa (Ma Oya) | 0.48 | 🟢 Normal | -0.010 |  |
| 2026-11-30 18:00:44 | Thanthirimale (Malwathu Oya) | 1.21 | 🟢 Normal | -0.010 |  |
| 2026-11-30 18:02:16 | Badalgama (Maha Oya) | 2.81 | 🟢 Normal | -0.011 |  |
| 2026-11-30 18:06:28 | Dunamale (Aththanagalu Oya) | 2.25 | 🟢 Normal | -0.019 |  |
| 2026-11-30 18:02:47 | Horowpothana (Yan Oya) | 1.98 | 🟢 Normal | -0.019 |  |
| 2026-11-30 18:04:09 | Holombuwa (Kelani Ganga) | 0.75 | 🟢 Normal | -0.020 |  |
| 2026-11-30 18:02:34 | Hanwella (Kelani Ganga) | 1.78 | 🟢 Normal | -0.020 |  |
| 2026-11-30 18:11:28 | Baddegama (Gin Ganga) | 1.90 | 🟢 Normal | -0.028 |  |
| 2026-11-30 18:05:12 | Thanamalwila (Kirindi Oya) | 1.40 | 🟢 Normal | -0.029 |  |
| 2026-11-30 18:01:43 | Pitabeddara (Nilwala Ganga) | 1.54 | 🟢 Normal | -0.030 |  |
| 2026-11-30 18:02:16 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.59 | 🟢 Normal | -0.030 |  |
| 2026-11-30 18:03:18 | Rathnapura (Kalu Ganga) | 2.05 | 🟢 Normal | -0.051 |  |
| 2026-11-30 18:04:21 | Ellagawa (Kalu Ganga) | 5.88 | 🟢 Normal | -0.063 |  |
| 2026-11-30 18:03:44 | Glencourse (Kelani Ganga) | 9.78 | 🟢 Normal | -0.071 |  |
| 2026-11-30 18:02:00 | Kithulgala (Kelani Ganga) | 1.69 | 🟢 Normal | -0.091 |  |

## River Water Level Charts by Station

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)