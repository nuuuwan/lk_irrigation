# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--11--29_14:26:07-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **328,928 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Panadugama — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **30** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-11-29 14:26:07 | Thanthirimale (Malwathu Oya) | 1.34 | 🟢 Normal | -0.007 |  |
| 2026-11-29 14:19:27 | Urawa (Nilwala Ganga) | 0.99 | 🟢 Normal | -0.018 |  |
| 2026-11-29 14:19:12 | Yaka Wewa (Ma Oya) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-11-29 14:10:26 | Holombuwa (Kelani Ganga) | 0.98 | 🟢 Normal | 0.000 |  |
| 2026-11-29 14:09:53 | Nakkala (Kumbukkan Oya) | 0.91 | 🟢 Normal | 0.000 |  |
| 2026-11-29 14:09:52 | Magura (Kalu Ganga) | 2.59 | 🟢 Normal | -0.223 |  |
| 2026-11-29 14:08:52 | Pitabeddara (Nilwala Ganga) | 1.44 | 🟢 Normal | -0.028 |  |
| 2026-11-29 14:08:40 | Panadugama (Nilwala Ganga) | 5.10 | 🟡 Alert | -0.056 |  |
| 2026-11-29 14:08:40 | Baddegama (Gin Ganga) | 2.62 | 🟢 Normal | -0.021 |  |
| 2026-11-29 14:06:58 | Katharagama (Menik Ganga) | 0.37 | 🟢 Normal | 0.000 |  |
| 2026-11-29 14:06:57 | Moraketiya (Walawe Ganga) | 1.82 | 🟢 Normal | -0.513 |  |
| 2026-11-29 14:05:59 | Rathnapura (Kalu Ganga) | 2.92 | 🟢 Normal | -0.156 |  |
| 2026-11-29 14:05:51 | Norwood (Kelani Ganga) | 0.86 | 🟢 Normal | 0.000 |  |
| 2026-11-29 14:05:31 | Peradeniya (Mahaweli Ganga) | 2.50 | 🟢 Normal | 0.000 |  |
| 2026-11-29 14:04:47 | Glencourse (Kelani Ganga) | 10.48 | 🟢 Normal | -0.068 |  |
| 2026-11-29 14:04:45 | Putupaula (Kalu Ganga) | 1.43 | 🟢 Normal | 0.028 | 🔺 Rising |
| 2026-11-29 14:04:33 | Kuda Oya (Kirindi Oya) | 1.95 | 🟢 Normal | 0.000 |  |
| 2026-11-29 14:03:46 | Deraniyagala (Kelani Ganga) | 0.76 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-11-29 14:03:28 | Hanwella (Kelani Ganga) | 2.64 | 🟢 Normal | -0.069 |  |
| 2026-11-29 14:03:23 | Badalgama (Maha Oya) | 3.10 | 🟢 Normal | -0.010 |  |
| 2026-11-29 14:02:58 | Galgamuwa (Mee Oya) | 0.28 | 🟢 Normal | -0.021 |  |
| 2026-11-29 14:02:57 | Giriulla (Maha Oya) | 1.82 | 🟢 Normal | -0.020 |  |
| 2026-11-29 14:02:57 | Dunamale (Aththanagalu Oya) | 3.08 | 🟢 Normal | -0.099 |  |
| 2026-11-29 14:02:51 | Kithulgala (Kelani Ganga) | 1.70 | 🟢 Normal | 0.197 | 🔺 Rising |
| 2026-11-29 14:02:48 | Norwood (Kelani Ganga) | 0.86 | 🟢 Normal | 0.000 |  |
| 2026-11-29 14:02:47 | Horowpothana (Yan Oya) | 2.17 | 🟢 Normal | 0.000 |  |
| 2026-11-29 14:02:46 | Thawalama (Gin Ganga) | 1.96 | 🟢 Normal | -0.043 |  |
| 2026-11-29 14:02:40 | Siyambalanduwa (Heda Oya) | 0.69 | 🟢 Normal | 0.000 |  |
| 2026-11-29 14:02:22 | Ellagawa (Kalu Ganga) | 6.93 | 🟢 Normal | -0.020 |  |
| 2026-11-29 14:02:18 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.80 | 🟢 Normal | -0.031 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-11-29 14:08:40 | Panadugama (Nilwala Ganga) | 5.10 | 🟡 Alert | -0.056 |  |
| 2026-11-29 14:02:51 | Kithulgala (Kelani Ganga) | 1.70 | 🟢 Normal | 0.197 | 🔺 Rising |
| 2026-11-29 14:01:05 | Nagalagam Street (Kelani Ganga) | 0.52 | 🟢 Normal | 0.133 | 🔺 Rising |
| 2026-11-29 14:04:45 | Putupaula (Kalu Ganga) | 1.43 | 🟢 Normal | 0.028 | 🔺 Rising |
| 2026-11-29 14:03:46 | Deraniyagala (Kelani Ganga) | 0.76 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-11-29 14:09:53 | Nakkala (Kumbukkan Oya) | 0.91 | 🟢 Normal | 0.000 |  |
| 2026-11-29 13:18:36 | Moragaswewa (Deduru Oya) | 1.19 | 🟢 Normal | 0.000 |  |
| 2026-11-29 14:01:17 | Nawalapitiya (Mahaweli Ganga) | 1.24 | 🟢 Normal | 0.000 |  |
| 2026-11-29 14:19:12 | Yaka Wewa (Ma Oya) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-11-29 14:02:47 | Horowpothana (Yan Oya) | 2.17 | 🟢 Normal | 0.000 |  |
| 2026-11-29 14:05:51 | Norwood (Kelani Ganga) | 0.86 | 🟢 Normal | 0.000 |  |
| 2026-11-29 14:02:40 | Siyambalanduwa (Heda Oya) | 0.69 | 🟢 Normal | 0.000 |  |
| 2026-11-29 14:06:58 | Katharagama (Menik Ganga) | 0.37 | 🟢 Normal | 0.000 |  |
| 2026-11-29 14:10:26 | Holombuwa (Kelani Ganga) | 0.98 | 🟢 Normal | 0.000 |  |
| 2026-11-29 14:05:31 | Peradeniya (Mahaweli Ganga) | 2.50 | 🟢 Normal | 0.000 |  |
| 2026-11-29 14:04:33 | Kuda Oya (Kirindi Oya) | 1.95 | 🟢 Normal | 0.000 |  |
| 2026-11-29 14:26:07 | Thanthirimale (Malwathu Oya) | 1.34 | 🟢 Normal | -0.007 |  |
| 2026-11-29 13:31:28 | Thalgahagoda (Nilwala Ganga) | 1.31 | 🟢 Normal | -0.008 |  |
| 2026-11-29 14:01:26 | Thanamalwila (Kirindi Oya) | 1.66 | 🟢 Normal | -0.010 |  |
| 2026-11-29 14:03:23 | Badalgama (Maha Oya) | 3.10 | 🟢 Normal | -0.010 |  |
| 2026-11-29 14:01:34 | Thaldena (Mahaweli Ganga) | 0.54 | 🟢 Normal | -0.010 |  |
| 2026-11-29 14:02:04 | Padiyathalawa (Maduru Oya) | 0.51 | 🟢 Normal | -0.011 |  |
| 2026-11-29 14:19:27 | Urawa (Nilwala Ganga) | 0.99 | 🟢 Normal | -0.018 |  |
| 2026-11-29 14:02:57 | Giriulla (Maha Oya) | 1.82 | 🟢 Normal | -0.020 |  |
| 2026-11-29 14:02:22 | Ellagawa (Kalu Ganga) | 6.93 | 🟢 Normal | -0.020 |  |
| 2026-11-29 14:02:58 | Galgamuwa (Mee Oya) | 0.28 | 🟢 Normal | -0.021 |  |
| 2026-11-29 14:08:40 | Baddegama (Gin Ganga) | 2.62 | 🟢 Normal | -0.021 |  |
| 2026-11-29 14:08:52 | Pitabeddara (Nilwala Ganga) | 1.44 | 🟢 Normal | -0.028 |  |
| 2026-11-29 14:02:18 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.80 | 🟢 Normal | -0.031 |  |
| 2026-11-29 14:00:13 | Wellawaya (Kirindi Oya) | 1.30 | 🟢 Normal | -0.040 |  |
| 2026-11-29 14:02:46 | Thawalama (Gin Ganga) | 1.96 | 🟢 Normal | -0.043 |  |
| 2026-11-29 14:04:47 | Glencourse (Kelani Ganga) | 10.48 | 🟢 Normal | -0.068 |  |
| 2026-11-29 14:03:28 | Hanwella (Kelani Ganga) | 2.64 | 🟢 Normal | -0.069 |  |
| 2026-11-29 14:01:52 | Manampitiya (Mahaweli Ganga) | 1.84 | 🟢 Normal | -0.097 |  |
| 2026-11-29 14:02:57 | Dunamale (Aththanagalu Oya) | 3.08 | 🟢 Normal | -0.099 |  |
| 2026-11-29 14:00:35 | Weraganthota (Mahaweli Ganga) | -2.32 | 🟢 Normal | -0.150 |  |
| 2026-11-29 14:05:59 | Rathnapura (Kalu Ganga) | 2.92 | 🟢 Normal | -0.156 |  |
| 2026-11-29 14:09:52 | Magura (Kalu Ganga) | 2.59 | 🟢 Normal | -0.223 |  |
| 2026-11-29 14:06:57 | Moraketiya (Walawe Ganga) | 1.82 | 🟢 Normal | -0.513 |  |

## River Water Level Charts by Station

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)