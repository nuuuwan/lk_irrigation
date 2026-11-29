# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--11--29_12:16:48-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **328,849 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Panadugama — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **39** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-11-29 12:16:48 | Panadugama (Nilwala Ganga) | 5.22 | 🟡 Alert | -0.043 |  |
| 2026-11-29 12:11:40 | Thalgahagoda (Nilwala Ganga) | 1.32 | 🟢 Normal | 0.000 |  |
| 2026-11-29 12:10:14 | Baddegama (Gin Ganga) | 2.67 | 🟢 Normal | -0.029 |  |
| 2026-11-29 12:09:36 | Magura (Kalu Ganga) | 2.89 | 🟢 Normal | -0.086 |  |
| 2026-11-29 12:07:31 | Glencourse (Kelani Ganga) | 10.56 | 🟢 Normal | -0.068 |  |
| 2026-11-29 12:07:11 | Manampitiya (Mahaweli Ganga) | 1.88 | 🟢 Normal | 0.027 | 🔺 Rising |
| 2026-11-29 12:06:55 | Padiyathalawa (Maduru Oya) | 0.54 | 🟢 Normal | 0.000 |  |
| 2026-11-29 12:06:48 | Urawa (Nilwala Ganga) | 1.03 | 🟢 Normal | -0.010 |  |
| 2026-11-29 12:05:44 | Deraniyagala (Kelani Ganga) | 0.70 | 🟢 Normal | 0.068 | 🔺 Rising |
| 2026-11-29 12:05:16 | Katharagama (Menik Ganga) | 0.37 | 🟢 Normal | 0.000 |  |
| 2026-11-29 12:04:59 | Putupaula (Kalu Ganga) | 1.42 | 🟢 Normal | -0.010 |  |
| 2026-11-29 12:04:49 | Holombuwa (Kelani Ganga) | 0.90 | 🟢 Normal | -0.021 |  |
| 2026-11-29 12:04:47 | Yaka Wewa (Ma Oya) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-11-29 12:03:42 | Kithulgala (Kelani Ganga) | 1.48 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-11-29 12:03:25 | Siyambalanduwa (Heda Oya) | 0.70 | 🟢 Normal | -0.010 |  |
| 2026-11-29 12:03:17 | Ellagawa (Kalu Ganga) | 6.94 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-11-29 12:03:11 | Hanwella (Kelani Ganga) | 2.78 | 🟢 Normal | -0.070 |  |
| 2026-11-29 12:03:02 | Thaldena (Mahaweli Ganga) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-11-29 12:02:55 | Moraketiya (Walawe Ganga) | 2.60 | 🟢 Normal | -0.496 |  |
| 2026-11-29 12:02:55 | Nagalagam Street (Kelani Ganga) | 0.40 | 🟢 Normal | 0.000 |  |
| 2026-11-29 12:02:52 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.86 | 🟢 Normal | -0.021 |  |
| 2026-11-29 12:02:50 | Rathnapura (Kalu Ganga) | 3.25 | 🟢 Normal | -0.192 |  |
| 2026-11-29 12:02:44 | Thanthirimale (Malwathu Oya) | 1.35 | 🟢 Normal | -0.007 |  |
| 2026-11-29 12:02:40 | Giriulla (Maha Oya) | 1.86 | 🟢 Normal | -0.020 |  |
| 2026-11-29 12:02:27 | Dunamale (Aththanagalu Oya) | 3.28 | 🟢 Normal | -0.050 |  |
| 2026-11-29 12:02:24 | Badalgama (Maha Oya) | 3.12 | 🟢 Normal | -0.010 |  |
| 2026-11-29 12:02:22 | Pitabeddara (Nilwala Ganga) | 1.51 | 🟢 Normal | -0.043 |  |
| 2026-11-29 12:02:19 | Nakkala (Kumbukkan Oya) | 0.92 | 🟢 Normal | -0.012 |  |
| 2026-11-29 12:02:16 | Thanamalwila (Kirindi Oya) | 1.69 | 🟢 Normal | -0.010 |  |
| 2026-11-29 12:02:12 | Nawalapitiya (Mahaweli Ganga) | 1.24 | 🟢 Normal | -0.010 |  |
| 2026-11-29 12:02:02 | Norwood (Kelani Ganga) | 0.85 | 🟢 Normal | -0.041 |  |
| 2026-11-29 12:02:00 | Thawalama (Gin Ganga) | 2.06 | 🟢 Normal | -0.091 |  |
| 2026-11-29 12:01:45 | Kuda Oya (Kirindi Oya) | 1.96 | 🟢 Normal | -0.010 |  |
| 2026-11-29 12:01:28 | Peradeniya (Mahaweli Ganga) | 2.50 | 🟢 Normal | -0.054 |  |
| 2026-11-29 12:01:16 | Galgamuwa (Mee Oya) | 0.32 | 🟢 Normal | -1.073 |  |
| 2026-11-29 12:01:01 | Horowpothana (Yan Oya) | 2.18 | 🟢 Normal | 0.000 |  |
| 2026-11-29 12:00:53 | Moragaswewa (Deduru Oya) | 1.19 | 🟢 Normal | 0.000 |  |
| 2026-11-29 12:00:49 | Weraganthota (Mahaweli Ganga) | -2.00 | 🟢 Normal | -0.080 |  |
| 2026-11-29 12:00:24 | Wellawaya (Kirindi Oya) | 1.38 | 🟢 Normal | -0.030 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-11-29 12:16:48 | Panadugama (Nilwala Ganga) | 5.22 | 🟡 Alert | -0.043 |  |
| 2026-11-29 12:05:44 | Deraniyagala (Kelani Ganga) | 0.70 | 🟢 Normal | 0.068 | 🔺 Rising |
| 2026-11-29 12:07:11 | Manampitiya (Mahaweli Ganga) | 1.88 | 🟢 Normal | 0.027 | 🔺 Rising |
| 2026-11-29 12:03:17 | Ellagawa (Kalu Ganga) | 6.94 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-11-29 12:03:42 | Kithulgala (Kelani Ganga) | 1.48 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-11-29 12:00:53 | Moragaswewa (Deduru Oya) | 1.19 | 🟢 Normal | 0.000 |  |
| 2026-11-29 12:04:47 | Yaka Wewa (Ma Oya) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-11-29 12:01:01 | Horowpothana (Yan Oya) | 2.18 | 🟢 Normal | 0.000 |  |
| 2026-11-29 12:06:55 | Padiyathalawa (Maduru Oya) | 0.54 | 🟢 Normal | 0.000 |  |
| 2026-11-29 12:02:55 | Nagalagam Street (Kelani Ganga) | 0.40 | 🟢 Normal | 0.000 |  |
| 2026-11-29 12:03:02 | Thaldena (Mahaweli Ganga) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-11-29 12:05:16 | Katharagama (Menik Ganga) | 0.37 | 🟢 Normal | 0.000 |  |
| 2026-11-29 12:11:40 | Thalgahagoda (Nilwala Ganga) | 1.32 | 🟢 Normal | 0.000 |  |
| 2026-11-29 12:02:44 | Thanthirimale (Malwathu Oya) | 1.35 | 🟢 Normal | -0.007 |  |
| 2026-11-29 12:03:25 | Siyambalanduwa (Heda Oya) | 0.70 | 🟢 Normal | -0.010 |  |
| 2026-11-29 12:02:16 | Thanamalwila (Kirindi Oya) | 1.69 | 🟢 Normal | -0.010 |  |
| 2026-11-29 12:02:12 | Nawalapitiya (Mahaweli Ganga) | 1.24 | 🟢 Normal | -0.010 |  |
| 2026-11-29 12:06:48 | Urawa (Nilwala Ganga) | 1.03 | 🟢 Normal | -0.010 |  |
| 2026-11-29 12:01:45 | Kuda Oya (Kirindi Oya) | 1.96 | 🟢 Normal | -0.010 |  |
| 2026-11-29 12:02:24 | Badalgama (Maha Oya) | 3.12 | 🟢 Normal | -0.010 |  |
| 2026-11-29 12:04:59 | Putupaula (Kalu Ganga) | 1.42 | 🟢 Normal | -0.010 |  |
| 2026-11-29 12:02:19 | Nakkala (Kumbukkan Oya) | 0.92 | 🟢 Normal | -0.012 |  |
| 2026-11-29 12:02:40 | Giriulla (Maha Oya) | 1.86 | 🟢 Normal | -0.020 |  |
| 2026-11-29 12:04:49 | Holombuwa (Kelani Ganga) | 0.90 | 🟢 Normal | -0.021 |  |
| 2026-11-29 12:02:52 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.86 | 🟢 Normal | -0.021 |  |
| 2026-11-29 12:10:14 | Baddegama (Gin Ganga) | 2.67 | 🟢 Normal | -0.029 |  |
| 2026-11-29 12:00:24 | Wellawaya (Kirindi Oya) | 1.38 | 🟢 Normal | -0.030 |  |
| 2026-11-29 12:02:02 | Norwood (Kelani Ganga) | 0.85 | 🟢 Normal | -0.041 |  |
| 2026-11-29 12:02:22 | Pitabeddara (Nilwala Ganga) | 1.51 | 🟢 Normal | -0.043 |  |
| 2026-11-29 12:02:27 | Dunamale (Aththanagalu Oya) | 3.28 | 🟢 Normal | -0.050 |  |
| 2026-11-29 12:01:28 | Peradeniya (Mahaweli Ganga) | 2.50 | 🟢 Normal | -0.054 |  |
| 2026-11-29 12:07:31 | Glencourse (Kelani Ganga) | 10.56 | 🟢 Normal | -0.068 |  |
| 2026-11-29 12:03:11 | Hanwella (Kelani Ganga) | 2.78 | 🟢 Normal | -0.070 |  |
| 2026-11-29 12:00:49 | Weraganthota (Mahaweli Ganga) | -2.00 | 🟢 Normal | -0.080 |  |
| 2026-11-29 12:09:36 | Magura (Kalu Ganga) | 2.89 | 🟢 Normal | -0.086 |  |
| 2026-11-29 12:02:00 | Thawalama (Gin Ganga) | 2.06 | 🟢 Normal | -0.091 |  |
| 2026-11-29 12:02:50 | Rathnapura (Kalu Ganga) | 3.25 | 🟢 Normal | -0.192 |  |
| 2026-11-29 12:02:55 | Moraketiya (Walawe Ganga) | 2.60 | 🟢 Normal | -0.496 |  |
| 2026-11-29 12:01:16 | Galgamuwa (Mee Oya) | 0.32 | 🟢 Normal | -1.073 |  |

## River Water Level Charts by Station

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)