# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--03_08:28:01-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **332,263 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Dunamale — Alert; 🟡 Panadugama — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **41** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-03 08:28:01 | Urawa (Nilwala Ganga) | 1.04 | 🟢 Normal | -0.041 |  |
| 2026-12-03 08:16:28 | Norwood (Kelani Ganga) | 0.88 | 🟢 Normal | 0.000 |  |
| 2026-12-03 08:16:27 | Norwood (Kelani Ganga) | 0.88 | 🟢 Normal | 0.000 |  |
| 2026-12-03 08:15:12 | Holombuwa (Kelani Ganga) | 0.95 | 🟢 Normal | -0.018 |  |
| 2026-12-03 08:12:51 | Nakkala (Kumbukkan Oya) | 0.91 | 🟢 Normal | 0.000 |  |
| 2026-12-03 08:11:59 | Peradeniya (Mahaweli Ganga) | 2.62 | 🟢 Normal | -0.028 |  |
| 2026-12-03 08:10:05 | Horowpothana (Yan Oya) | 4.72 | 🟢 Normal | -0.009 |  |
| 2026-12-03 08:09:01 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.89 | 🟢 Normal | 0.000 |  |
| 2026-12-03 08:08:52 | Magura (Kalu Ganga) | 3.54 | 🟢 Normal | -0.194 |  |
| 2026-12-03 08:06:23 | Galgamuwa (Mee Oya) | 0.34 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-03 08:06:18 | Badalgama (Maha Oya) | 4.05 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-03 08:06:12 | Panadugama (Nilwala Ganga) | 5.17 | 🟡 Alert | -0.182 |  |
| 2026-12-03 08:06:11 | Giriulla (Maha Oya) | 2.76 | 🟢 Normal | -0.161 |  |
| 2026-12-03 08:06:09 | Nawalapitiya (Mahaweli Ganga) | 1.25 | 🟢 Normal | -0.018 |  |
| 2026-12-03 08:05:05 | Thawalama (Gin Ganga) | 2.19 | 🟢 Normal | -0.118 |  |
| 2026-12-03 08:05:02 | Moraketiya (Walawe Ganga) | 1.80 | 🟢 Normal | -0.010 |  |
| 2026-12-03 08:04:56 | Glencourse (Kelani Ganga) | 10.75 | 🟢 Normal | -0.159 |  |
| 2026-12-03 08:04:49 | Rathnapura (Kalu Ganga) | 2.21 | 🟢 Normal | -0.108 |  |
| 2026-12-03 08:04:41 | Kuda Oya (Kirindi Oya) | 1.67 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-03 08:03:57 | Moragaswewa (Deduru Oya) | 0.42 | 🟢 Normal | 0.000 |  |
| 2026-12-03 08:03:52 | Weraganthota (Mahaweli Ganga) | -1.74 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-03 08:03:37 | Siyambalanduwa (Heda Oya) | 0.70 | 🟢 Normal | -0.005 |  |
| 2026-12-03 08:03:36 | Katharagama (Menik Ganga) | 0.32 | 🟢 Normal | 0.000 |  |
| 2026-12-03 08:03:31 | Kithulgala (Kelani Ganga) | 1.59 | 🟢 Normal | -0.374 |  |
| 2026-12-03 08:03:24 | Hanwella (Kelani Ganga) | 3.33 | 🟢 Normal | -0.090 |  |
| 2026-12-03 08:03:15 | Ellagawa (Kalu Ganga) | 6.10 | 🟢 Normal | 0.947 | 🔺 Rising |
| 2026-12-03 08:03:03 | Thanthirimale (Malwathu Oya) | 2.39 | 🟢 Normal | 0.034 | 🔺 Rising |
| 2026-12-03 08:02:55 | Thaldena (Mahaweli Ganga) | 0.49 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-03 08:02:48 | Dunamale (Aththanagalu Oya) | 3.56 | 🟡 Alert | -0.034 |  |
| 2026-12-03 08:02:46 | Yaka Wewa (Ma Oya) | 1.70 | 🟢 Normal | -0.476 |  |
| 2026-12-03 08:02:39 | Deraniyagala (Kelani Ganga) | 0.63 | 🟢 Normal | 0.000 |  |
| 2026-12-03 08:02:38 | Padiyathalawa (Maduru Oya) | 1.08 | 🟢 Normal | -0.020 |  |
| 2026-12-03 08:02:34 | Baddegama (Gin Ganga) | 2.68 | 🟢 Normal | 0.000 |  |
| 2026-12-03 08:02:22 | Manampitiya (Mahaweli Ganga) | 2.17 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-03 08:01:59 | Wellawaya (Kirindi Oya) | 1.39 | 🟢 Normal | 0.000 |  |
| 2026-12-03 08:01:58 | Pitabeddara (Nilwala Ganga) | 1.95 | 🟢 Normal | -0.192 |  |
| 2026-12-03 08:01:53 | Putupaula (Kalu Ganga) | 1.20 | 🟢 Normal | 0.034 | 🔺 Rising |
| 2026-12-03 08:01:14 | Thanamalwila (Kirindi Oya) | 1.52 | 🟢 Normal | 0.147 | 🔺 Rising |
| 2026-12-03 08:00:42 | Nagalagam Street (Kelani Ganga) | 0.72 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-03 08:00:06 | Nakkala (Kumbukkan Oya) | 0.91 | 🟢 Normal | 0.000 |  |
| 2026-12-03 07:53:02 | Panadugama (Nilwala Ganga) | 5.21 | 🟡 Alert | -0.182 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-03 08:02:48 | Dunamale (Aththanagalu Oya) | 3.56 | 🟡 Alert | -0.034 |  |
| 2026-12-03 08:06:12 | Panadugama (Nilwala Ganga) | 5.17 | 🟡 Alert | -0.182 |  |
| 2026-12-03 08:03:15 | Ellagawa (Kalu Ganga) | 6.10 | 🟢 Normal | 0.947 | 🔺 Rising |
| 2026-12-03 08:01:14 | Thanamalwila (Kirindi Oya) | 1.52 | 🟢 Normal | 0.147 | 🔺 Rising |
| 2026-12-03 08:03:03 | Thanthirimale (Malwathu Oya) | 2.39 | 🟢 Normal | 0.034 | 🔺 Rising |
| 2026-12-03 08:01:53 | Putupaula (Kalu Ganga) | 1.20 | 🟢 Normal | 0.034 | 🔺 Rising |
| 2026-12-03 08:02:55 | Thaldena (Mahaweli Ganga) | 0.49 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-03 08:00:42 | Nagalagam Street (Kelani Ganga) | 0.72 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-03 08:02:22 | Manampitiya (Mahaweli Ganga) | 2.17 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-03 08:06:18 | Badalgama (Maha Oya) | 4.05 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-03 07:04:36 | Thalgahagoda (Nilwala Ganga) | 1.32 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-03 08:03:52 | Weraganthota (Mahaweli Ganga) | -1.74 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-03 08:04:41 | Kuda Oya (Kirindi Oya) | 1.67 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-03 08:06:23 | Galgamuwa (Mee Oya) | 0.34 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-03 08:01:59 | Wellawaya (Kirindi Oya) | 1.39 | 🟢 Normal | 0.000 |  |
| 2026-12-03 08:12:51 | Nakkala (Kumbukkan Oya) | 0.91 | 🟢 Normal | 0.000 |  |
| 2026-12-03 08:03:57 | Moragaswewa (Deduru Oya) | 0.42 | 🟢 Normal | 0.000 |  |
| 2026-12-03 08:16:28 | Norwood (Kelani Ganga) | 0.88 | 🟢 Normal | 0.000 |  |
| 2026-12-03 08:02:39 | Deraniyagala (Kelani Ganga) | 0.63 | 🟢 Normal | 0.000 |  |
| 2026-12-03 08:02:34 | Baddegama (Gin Ganga) | 2.68 | 🟢 Normal | 0.000 |  |
| 2026-12-03 08:03:36 | Katharagama (Menik Ganga) | 0.32 | 🟢 Normal | 0.000 |  |
| 2026-12-03 08:09:01 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.89 | 🟢 Normal | 0.000 |  |
| 2026-12-03 08:03:37 | Siyambalanduwa (Heda Oya) | 0.70 | 🟢 Normal | -0.005 |  |
| 2026-12-03 08:10:05 | Horowpothana (Yan Oya) | 4.72 | 🟢 Normal | -0.009 |  |
| 2026-12-03 08:05:02 | Moraketiya (Walawe Ganga) | 1.80 | 🟢 Normal | -0.010 |  |
| 2026-12-03 08:15:12 | Holombuwa (Kelani Ganga) | 0.95 | 🟢 Normal | -0.018 |  |
| 2026-12-03 08:06:09 | Nawalapitiya (Mahaweli Ganga) | 1.25 | 🟢 Normal | -0.018 |  |
| 2026-12-03 08:02:38 | Padiyathalawa (Maduru Oya) | 1.08 | 🟢 Normal | -0.020 |  |
| 2026-12-03 08:11:59 | Peradeniya (Mahaweli Ganga) | 2.62 | 🟢 Normal | -0.028 |  |
| 2026-12-03 08:28:01 | Urawa (Nilwala Ganga) | 1.04 | 🟢 Normal | -0.041 |  |
| 2026-12-03 08:03:24 | Hanwella (Kelani Ganga) | 3.33 | 🟢 Normal | -0.090 |  |
| 2026-12-03 08:04:49 | Rathnapura (Kalu Ganga) | 2.21 | 🟢 Normal | -0.108 |  |
| 2026-12-03 08:05:05 | Thawalama (Gin Ganga) | 2.19 | 🟢 Normal | -0.118 |  |
| 2026-12-03 08:04:56 | Glencourse (Kelani Ganga) | 10.75 | 🟢 Normal | -0.159 |  |
| 2026-12-03 08:06:11 | Giriulla (Maha Oya) | 2.76 | 🟢 Normal | -0.161 |  |
| 2026-12-03 08:01:58 | Pitabeddara (Nilwala Ganga) | 1.95 | 🟢 Normal | -0.192 |  |
| 2026-12-03 08:08:52 | Magura (Kalu Ganga) | 3.54 | 🟢 Normal | -0.194 |  |
| 2026-12-03 08:03:31 | Kithulgala (Kelani Ganga) | 1.59 | 🟢 Normal | -0.374 |  |
| 2026-12-03 08:02:46 | Yaka Wewa (Ma Oya) | 1.70 | 🟢 Normal | -0.476 |  |

## River Water Level Charts by Station

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)