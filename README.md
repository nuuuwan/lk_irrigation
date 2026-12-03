# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--03_10:19:59-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **332,342 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Dunamale — Alert; 🟡 Panadugama — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **39** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-03 10:19:59 | Baddegama (Gin Ganga) | 2.67 | 🟢 Normal | -0.008 |  |
| 2026-12-03 10:15:14 | Magura (Kalu Ganga) | 3.20 | 🟢 Normal | -0.186 |  |
| 2026-12-03 10:12:28 | Urawa (Nilwala Ganga) | 1.01 | 🟢 Normal | -0.009 |  |
| 2026-12-03 10:12:24 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.88 | 🟢 Normal | -0.020 |  |
| 2026-12-03 10:11:15 | Padiyathalawa (Maduru Oya) | 1.08 | 🟢 Normal | 0.000 |  |
| 2026-12-03 10:10:24 | Glencourse (Kelani Ganga) | 10.48 | 🟢 Normal | -0.128 |  |
| 2026-12-03 10:09:06 | Nakkala (Kumbukkan Oya) | 0.90 | 🟢 Normal | -0.005 |  |
| 2026-12-03 10:08:38 | Thalgahagoda (Nilwala Ganga) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-12-03 10:07:58 | Thanamalwila (Kirindi Oya) | 1.59 | 🟢 Normal | 0.000 |  |
| 2026-12-03 10:07:40 | Panadugama (Nilwala Ganga) | 5.10 | 🟡 Alert | -0.060 |  |
| 2026-12-03 10:06:38 | Kuda Oya (Kirindi Oya) | 1.68 | 🟢 Normal | 0.000 |  |
| 2026-12-03 10:05:57 | Thawalama (Gin Ganga) | 2.00 | 🟢 Normal | -0.094 |  |
| 2026-12-03 10:05:50 | Weraganthota (Mahaweli Ganga) | -1.81 | 🟢 Normal | -0.019 |  |
| 2026-12-03 10:05:43 | Badalgama (Maha Oya) | 3.91 | 🟢 Normal | -0.094 |  |
| 2026-12-03 10:05:16 | Rathnapura (Kalu Ganga) | 2.07 | 🟢 Normal | -0.077 |  |
| 2026-12-03 10:05:13 | Katharagama (Menik Ganga) | 0.32 | 🟢 Normal | 0.000 |  |
| 2026-12-03 10:05:09 | Nawalapitiya (Mahaweli Ganga) | 1.23 | 🟢 Normal | -0.009 |  |
| 2026-12-03 10:04:54 | Ellagawa (Kalu Ganga) | 6.03 | 🟢 Normal | -0.030 |  |
| 2026-12-03 10:04:29 | Peradeniya (Mahaweli Ganga) | 2.52 | 🟢 Normal | -0.076 |  |
| 2026-12-03 10:04:29 | Nagalagam Street (Kelani Ganga) | 0.70 | 🟢 Normal | -0.014 |  |
| 2026-12-03 10:04:27 | Moraketiya (Walawe Ganga) | 1.78 | 🟢 Normal | -0.010 |  |
| 2026-12-03 10:04:15 | Kithulgala (Kelani Ganga) | 1.34 | 🟢 Normal | 0.070 | 🔺 Rising |
| 2026-12-03 10:04:09 | Putupaula (Kalu Ganga) | 1.24 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-03 10:03:54 | Holombuwa (Kelani Ganga) | 0.90 | 🟢 Normal | -0.030 |  |
| 2026-12-03 10:03:53 | Thanthirimale (Malwathu Oya) | 2.42 | 🟢 Normal | 0.000 |  |
| 2026-12-03 10:03:05 | Moragaswewa (Deduru Oya) | 0.43 | 🟢 Normal | 0.000 |  |
| 2026-12-03 10:02:59 | Manampitiya (Mahaweli Ganga) | 2.14 | 🟢 Normal | -0.030 |  |
| 2026-12-03 10:02:57 | Norwood (Kelani Ganga) | 0.86 | 🟢 Normal | -0.010 |  |
| 2026-12-03 10:02:53 | Deraniyagala (Kelani Ganga) | 0.61 | 🟢 Normal | 0.000 |  |
| 2026-12-03 10:02:37 | Hanwella (Kelani Ganga) | 3.11 | 🟢 Normal | -0.122 |  |
| 2026-12-03 10:02:22 | Wellawaya (Kirindi Oya) | 1.40 | 🟢 Normal | 0.000 |  |
| 2026-12-03 10:02:19 | Galgamuwa (Mee Oya) | 0.37 | 🟢 Normal | 0.000 |  |
| 2026-12-03 10:02:18 | Giriulla (Maha Oya) | 2.56 | 🟢 Normal | -0.090 |  |
| 2026-12-03 10:02:00 | Horowpothana (Yan Oya) | 4.70 | 🟢 Normal | -0.020 |  |
| 2026-12-03 10:01:57 | Thaldena (Mahaweli Ganga) | 0.48 | 🟢 Normal | -0.010 |  |
| 2026-12-03 10:01:43 | Dunamale (Aththanagalu Oya) | 3.47 | 🟡 Alert | -0.053 |  |
| 2026-12-03 10:01:42 | Pitabeddara (Nilwala Ganga) | 1.68 | 🟢 Normal | -0.135 |  |
| 2026-12-03 10:01:13 | Yaka Wewa (Ma Oya) | 1.20 | 🟢 Normal | -0.221 |  |
| 2026-12-03 10:00:17 | Siyambalanduwa (Heda Oya) | 0.69 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-03 10:01:43 | Dunamale (Aththanagalu Oya) | 3.47 | 🟡 Alert | -0.053 |  |
| 2026-12-03 10:07:40 | Panadugama (Nilwala Ganga) | 5.10 | 🟡 Alert | -0.060 |  |
| 2026-12-03 10:04:15 | Kithulgala (Kelani Ganga) | 1.34 | 🟢 Normal | 0.070 | 🔺 Rising |
| 2026-12-03 10:04:09 | Putupaula (Kalu Ganga) | 1.24 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-03 10:02:22 | Wellawaya (Kirindi Oya) | 1.40 | 🟢 Normal | 0.000 |  |
| 2026-12-03 10:03:05 | Moragaswewa (Deduru Oya) | 0.43 | 🟢 Normal | 0.000 |  |
| 2026-12-03 10:02:19 | Galgamuwa (Mee Oya) | 0.37 | 🟢 Normal | 0.000 |  |
| 2026-12-03 10:02:53 | Deraniyagala (Kelani Ganga) | 0.61 | 🟢 Normal | 0.000 |  |
| 2026-12-03 10:11:15 | Padiyathalawa (Maduru Oya) | 1.08 | 🟢 Normal | 0.000 |  |
| 2026-12-03 10:00:17 | Siyambalanduwa (Heda Oya) | 0.69 | 🟢 Normal | 0.000 |  |
| 2026-12-03 10:05:13 | Katharagama (Menik Ganga) | 0.32 | 🟢 Normal | 0.000 |  |
| 2026-12-03 10:03:53 | Thanthirimale (Malwathu Oya) | 2.42 | 🟢 Normal | 0.000 |  |
| 2026-12-03 10:08:38 | Thalgahagoda (Nilwala Ganga) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-12-03 10:06:38 | Kuda Oya (Kirindi Oya) | 1.68 | 🟢 Normal | 0.000 |  |
| 2026-12-03 10:07:58 | Thanamalwila (Kirindi Oya) | 1.59 | 🟢 Normal | 0.000 |  |
| 2026-12-03 10:09:06 | Nakkala (Kumbukkan Oya) | 0.90 | 🟢 Normal | -0.005 |  |
| 2026-12-03 10:19:59 | Baddegama (Gin Ganga) | 2.67 | 🟢 Normal | -0.008 |  |
| 2026-12-03 10:12:28 | Urawa (Nilwala Ganga) | 1.01 | 🟢 Normal | -0.009 |  |
| 2026-12-03 10:05:09 | Nawalapitiya (Mahaweli Ganga) | 1.23 | 🟢 Normal | -0.009 |  |
| 2026-12-03 10:04:27 | Moraketiya (Walawe Ganga) | 1.78 | 🟢 Normal | -0.010 |  |
| 2026-12-03 10:02:57 | Norwood (Kelani Ganga) | 0.86 | 🟢 Normal | -0.010 |  |
| 2026-12-03 10:01:57 | Thaldena (Mahaweli Ganga) | 0.48 | 🟢 Normal | -0.010 |  |
| 2026-12-03 10:04:29 | Nagalagam Street (Kelani Ganga) | 0.70 | 🟢 Normal | -0.014 |  |
| 2026-12-03 10:05:50 | Weraganthota (Mahaweli Ganga) | -1.81 | 🟢 Normal | -0.019 |  |
| 2026-12-03 10:02:00 | Horowpothana (Yan Oya) | 4.70 | 🟢 Normal | -0.020 |  |
| 2026-12-03 10:12:24 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.88 | 🟢 Normal | -0.020 |  |
| 2026-12-03 10:02:59 | Manampitiya (Mahaweli Ganga) | 2.14 | 🟢 Normal | -0.030 |  |
| 2026-12-03 10:03:54 | Holombuwa (Kelani Ganga) | 0.90 | 🟢 Normal | -0.030 |  |
| 2026-12-03 10:04:54 | Ellagawa (Kalu Ganga) | 6.03 | 🟢 Normal | -0.030 |  |
| 2026-12-03 10:04:29 | Peradeniya (Mahaweli Ganga) | 2.52 | 🟢 Normal | -0.076 |  |
| 2026-12-03 10:05:16 | Rathnapura (Kalu Ganga) | 2.07 | 🟢 Normal | -0.077 |  |
| 2026-12-03 10:02:18 | Giriulla (Maha Oya) | 2.56 | 🟢 Normal | -0.090 |  |
| 2026-12-03 10:05:43 | Badalgama (Maha Oya) | 3.91 | 🟢 Normal | -0.094 |  |
| 2026-12-03 10:05:57 | Thawalama (Gin Ganga) | 2.00 | 🟢 Normal | -0.094 |  |
| 2026-12-03 10:02:37 | Hanwella (Kelani Ganga) | 3.11 | 🟢 Normal | -0.122 |  |
| 2026-12-03 10:10:24 | Glencourse (Kelani Ganga) | 10.48 | 🟢 Normal | -0.128 |  |
| 2026-12-03 10:01:42 | Pitabeddara (Nilwala Ganga) | 1.68 | 🟢 Normal | -0.135 |  |
| 2026-12-03 10:15:14 | Magura (Kalu Ganga) | 3.20 | 🟢 Normal | -0.186 |  |
| 2026-12-03 10:01:13 | Yaka Wewa (Ma Oya) | 1.20 | 🟢 Normal | -0.221 |  |

## River Water Level Charts by Station

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)