# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--11--29_22:26:31-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **329,232 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟠 Panadugama — Minor Flood
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **37** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-11-29 22:26:31 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.52 | 🟢 Normal | -0.017 |  |
| 2026-11-29 22:08:24 | Thawalama (Gin Ganga) | 2.03 | 🟢 Normal | -0.019 |  |
| 2026-11-29 22:08:17 | Moragaswewa (Deduru Oya) | 1.16 | 🟢 Normal | -0.009 |  |
| 2026-11-29 22:06:58 | Baddegama (Gin Ganga) | 2.31 | 🟢 Normal | -0.039 |  |
| 2026-11-29 22:06:48 | Badalgama (Maha Oya) | 2.99 | 🟢 Normal | -0.019 |  |
| 2026-11-29 22:06:30 | Giriulla (Maha Oya) | 1.67 | 🟢 Normal | -0.019 |  |
| 2026-11-29 22:06:28 | Thalgahagoda (Nilwala Ganga) | 1.36 | 🟢 Normal | 0.018 | 🔺 Rising |
| 2026-11-29 22:06:13 | Putupaula (Kalu Ganga) | 1.43 | 🟢 Normal | -0.028 |  |
| 2026-11-29 22:05:19 | Holombuwa (Kelani Ganga) | 0.86 | 🟢 Normal | 0.000 |  |
| 2026-11-29 22:05:05 | Peradeniya (Mahaweli Ganga) | 2.56 | 🟢 Normal | 0.080 | 🔺 Rising |
| 2026-11-29 22:04:51 | Katharagama (Menik Ganga) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-11-29 22:04:49 | Thaldena (Mahaweli Ganga) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-11-29 22:04:46 | Urawa (Nilwala Ganga) | 2.40 | 🟢 Normal | -0.390 |  |
| 2026-11-29 22:04:24 | Padiyathalawa (Maduru Oya) | 0.48 | 🟢 Normal | -0.021 |  |
| 2026-11-29 22:03:45 | Deraniyagala (Kelani Ganga) | 0.74 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-11-29 22:03:30 | Panadugama (Nilwala Ganga) | 6.07 | 🟠 Minor Flood | 0.022 | 🔺 Rising |
| 2026-11-29 22:03:27 | Dunamale (Aththanagalu Oya) | 2.62 | 🟢 Normal | -0.060 |  |
| 2026-11-29 22:03:06 | Nagalagam Street (Kelani Ganga) | 0.37 | 🟢 Normal | -0.095 |  |
| 2026-11-29 22:02:55 | Moraketiya (Walawe Ganga) | 1.73 | 🟢 Normal | 0.000 |  |
| 2026-11-29 22:02:51 | Siyambalanduwa (Heda Oya) | 0.67 | 🟢 Normal | 0.000 |  |
| 2026-11-29 22:02:45 | Norwood (Kelani Ganga) | 0.87 | 🟢 Normal | 0.000 |  |
| 2026-11-29 22:02:35 | Hanwella (Kelani Ganga) | 2.13 | 🟢 Normal | -0.040 |  |
| 2026-11-29 22:02:20 | Manampitiya (Mahaweli Ganga) | 1.44 | 🟢 Normal | -0.049 |  |
| 2026-11-29 22:02:16 | Nawalapitiya (Mahaweli Ganga) | 1.22 | 🟢 Normal | 0.000 |  |
| 2026-11-29 22:02:11 | Glencourse (Kelani Ganga) | 10.21 | 🟢 Normal | 0.141 | 🔺 Rising |
| 2026-11-29 22:02:10 | Kithulgala (Kelani Ganga) | 1.70 | 🟢 Normal | 0.104 | 🔺 Rising |
| 2026-11-29 22:02:05 | Kuda Oya (Kirindi Oya) | 1.89 | 🟢 Normal | -0.010 |  |
| 2026-11-29 22:02:04 | Rathnapura (Kalu Ganga) | 2.87 | 🟢 Normal | 0.168 | 🔺 Rising |
| 2026-11-29 22:01:51 | Yaka Wewa (Ma Oya) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-11-29 22:01:34 | Horowpothana (Yan Oya) | 2.15 | 🟢 Normal | 0.000 |  |
| 2026-11-29 22:01:29 | Nakkala (Kumbukkan Oya) | 0.86 | 🟢 Normal | 0.000 |  |
| 2026-11-29 22:01:25 | Wellawaya (Kirindi Oya) | 1.37 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-11-29 22:01:17 | Thanamalwila (Kirindi Oya) | 1.58 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-11-29 22:01:14 | Pitabeddara (Nilwala Ganga) | 3.80 | 🟢 Normal | -0.060 |  |
| 2026-11-29 22:01:09 | Ellagawa (Kalu Ganga) | 6.35 | 🟢 Normal | -0.092 |  |
| 2026-11-29 22:00:15 | Magura (Kalu Ganga) | 2.97 | 🟢 Normal | 108.000 | 🔺 Rising |
| 2026-11-29 22:00:14 | Magura (Kalu Ganga) | 2.94 | 🟢 Normal | 108.000 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-11-29 22:03:30 | Panadugama (Nilwala Ganga) | 6.07 | 🟠 Minor Flood | 0.022 | 🔺 Rising |
| 2026-11-29 22:00:15 | Magura (Kalu Ganga) | 2.97 | 🟢 Normal | 108.000 | 🔺 Rising |
| 2026-11-29 22:02:04 | Rathnapura (Kalu Ganga) | 2.87 | 🟢 Normal | 0.168 | 🔺 Rising |
| 2026-11-29 22:02:11 | Glencourse (Kelani Ganga) | 10.21 | 🟢 Normal | 0.141 | 🔺 Rising |
| 2026-11-29 22:02:10 | Kithulgala (Kelani Ganga) | 1.70 | 🟢 Normal | 0.104 | 🔺 Rising |
| 2026-11-29 22:05:05 | Peradeniya (Mahaweli Ganga) | 2.56 | 🟢 Normal | 0.080 | 🔺 Rising |
| 2026-11-29 22:01:25 | Wellawaya (Kirindi Oya) | 1.37 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-11-29 22:03:45 | Deraniyagala (Kelani Ganga) | 0.74 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-11-29 22:06:28 | Thalgahagoda (Nilwala Ganga) | 1.36 | 🟢 Normal | 0.018 | 🔺 Rising |
| 2026-11-29 22:01:17 | Thanamalwila (Kirindi Oya) | 1.58 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-11-29 22:01:29 | Nakkala (Kumbukkan Oya) | 0.86 | 🟢 Normal | 0.000 |  |
| 2026-11-29 22:02:16 | Nawalapitiya (Mahaweli Ganga) | 1.22 | 🟢 Normal | 0.000 |  |
| 2026-11-29 22:01:51 | Yaka Wewa (Ma Oya) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-11-29 22:01:34 | Horowpothana (Yan Oya) | 2.15 | 🟢 Normal | 0.000 |  |
| 2026-11-29 22:02:45 | Norwood (Kelani Ganga) | 0.87 | 🟢 Normal | 0.000 |  |
| 2026-11-29 22:02:55 | Moraketiya (Walawe Ganga) | 1.73 | 🟢 Normal | 0.000 |  |
| 2026-11-29 22:02:51 | Siyambalanduwa (Heda Oya) | 0.67 | 🟢 Normal | 0.000 |  |
| 2026-11-29 22:04:49 | Thaldena (Mahaweli Ganga) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-11-29 22:04:51 | Katharagama (Menik Ganga) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-11-29 22:05:19 | Holombuwa (Kelani Ganga) | 0.86 | 🟢 Normal | 0.000 |  |
| 2026-11-29 22:08:17 | Moragaswewa (Deduru Oya) | 1.16 | 🟢 Normal | -0.009 |  |
| 2026-11-29 22:02:05 | Kuda Oya (Kirindi Oya) | 1.89 | 🟢 Normal | -0.010 |  |
| 2026-11-29 18:00:42 | Thanthirimale (Malwathu Oya) | 1.32 | 🟢 Normal | -0.010 |  |
| 2026-11-29 18:03:03 | Galgamuwa (Mee Oya) | 0.21 | 🟢 Normal | -0.011 |  |
| 2026-11-29 22:26:31 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.52 | 🟢 Normal | -0.017 |  |
| 2026-11-29 22:08:24 | Thawalama (Gin Ganga) | 2.03 | 🟢 Normal | -0.019 |  |
| 2026-11-29 22:06:30 | Giriulla (Maha Oya) | 1.67 | 🟢 Normal | -0.019 |  |
| 2026-11-29 22:06:48 | Badalgama (Maha Oya) | 2.99 | 🟢 Normal | -0.019 |  |
| 2026-11-29 22:04:24 | Padiyathalawa (Maduru Oya) | 0.48 | 🟢 Normal | -0.021 |  |
| 2026-11-29 22:06:13 | Putupaula (Kalu Ganga) | 1.43 | 🟢 Normal | -0.028 |  |
| 2026-11-29 22:06:58 | Baddegama (Gin Ganga) | 2.31 | 🟢 Normal | -0.039 |  |
| 2026-11-29 22:02:35 | Hanwella (Kelani Ganga) | 2.13 | 🟢 Normal | -0.040 |  |
| 2026-11-29 22:02:20 | Manampitiya (Mahaweli Ganga) | 1.44 | 🟢 Normal | -0.049 |  |
| 2026-11-29 22:03:27 | Dunamale (Aththanagalu Oya) | 2.62 | 🟢 Normal | -0.060 |  |
| 2026-11-29 22:01:14 | Pitabeddara (Nilwala Ganga) | 3.80 | 🟢 Normal | -0.060 |  |
| 2026-11-29 18:00:42 | Weraganthota (Mahaweli Ganga) | -2.86 | 🟢 Normal | -0.090 |  |
| 2026-11-29 22:01:09 | Ellagawa (Kalu Ganga) | 6.35 | 🟢 Normal | -0.092 |  |
| 2026-11-29 22:03:06 | Nagalagam Street (Kelani Ganga) | 0.37 | 🟢 Normal | -0.095 |  |
| 2026-11-29 22:04:46 | Urawa (Nilwala Ganga) | 2.40 | 🟢 Normal | -0.390 |  |

## River Water Level Charts by Station

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)