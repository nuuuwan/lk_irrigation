# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--04_01:24:03-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **332,906 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Magura — Alert; 🟡 Thalgahagoda — Alert; 🟡 Panadugama — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **28** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-04 01:24:03 | Rathnapura (Kalu Ganga) | 2.33 | 🟢 Normal | 0.000 |  |
| 2026-12-04 01:18:49 | Thawalama (Gin Ganga) | 3.90 | 🟢 Normal | -0.275 |  |
| 2026-12-04 01:16:20 | Pitabeddara (Nilwala Ganga) | 1.78 | 🟢 Normal | -0.058 |  |
| 2026-12-04 01:11:53 | Holombuwa (Kelani Ganga) | 0.95 | 🟢 Normal | 0.000 |  |
| 2026-12-04 01:08:20 | Thalgahagoda (Nilwala Ganga) | 1.45 | 🟡 Alert | 0.000 |  |
| 2026-12-04 01:06:53 | Baddegama (Gin Ganga) | 2.78 | 🟢 Normal | 0.064 | 🔺 Rising |
| 2026-12-04 01:06:21 | Manampitiya (Mahaweli Ganga) | 2.54 | 🟢 Normal | 0.088 | 🔺 Rising |
| 2026-12-04 01:05:58 | Holombuwa (Kelani Ganga) | 0.95 | 🟢 Normal | 0.000 |  |
| 2026-12-04 01:05:23 | Padiyathalawa (Maduru Oya) | 1.10 | 🟢 Normal | -0.095 |  |
| 2026-12-04 01:04:55 | Deraniyagala (Kelani Ganga) | 0.83 | 🟢 Normal | -0.030 |  |
| 2026-12-04 01:04:19 | Nawalapitiya (Mahaweli Ganga) | 1.33 | 🟢 Normal | -0.034 |  |
| 2026-12-04 01:04:10 | Hanwella (Kelani Ganga) | 3.10 | 🟢 Normal | 0.000 |  |
| 2026-12-04 01:03:58 | Thaldena (Mahaweli Ganga) | 0.86 | 🟢 Normal | -0.031 |  |
| 2026-12-04 01:03:45 | Kithulgala (Kelani Ganga) | 1.69 | 🟢 Normal | 0.000 |  |
| 2026-12-04 01:03:31 | Badalgama (Maha Oya) | 3.24 | 🟢 Normal | -0.034 |  |
| 2026-12-04 01:03:15 | Norwood (Kelani Ganga) | 0.84 | 🟢 Normal | -0.011 |  |
| 2026-12-04 01:02:47 | Nakkala (Kumbukkan Oya) | 2.18 | 🟢 Normal | -0.229 |  |
| 2026-12-04 01:02:38 | Nagalagam Street (Kelani Ganga) | 0.73 | 🟢 Normal | -0.031 |  |
| 2026-12-04 01:02:25 | Giriulla (Maha Oya) | 2.31 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-04 01:02:25 | Yaka Wewa (Ma Oya) | 1.10 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-04 01:01:59 | Thanamalwila (Kirindi Oya) | 1.32 | 🟢 Normal | -0.010 |  |
| 2026-12-04 01:01:56 | Horowpothana (Yan Oya) | 3.94 | 🟢 Normal | -0.268 |  |
| 2026-12-04 01:01:31 | Ellagawa (Kalu Ganga) | 5.68 | 🟢 Normal | 0.000 |  |
| 2026-12-04 01:01:11 | Moragaswewa (Deduru Oya) | 1.46 | 🟢 Normal | 0.091 | 🔺 Rising |
| 2026-12-04 01:01:10 | Kuda Oya (Kirindi Oya) | 1.63 | 🟢 Normal | -0.010 |  |
| 2026-12-04 01:00:40 | Glencourse (Kelani Ganga) | 11.00 | 🟢 Normal | -0.052 |  |
| 2026-12-04 01:00:24 | Siyambalanduwa (Heda Oya) | 1.58 | 🟢 Normal | -0.093 |  |
| 2026-12-04 01:00:15 | Wellawaya (Kirindi Oya) | 1.33 | 🟢 Normal | -0.021 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-04 00:16:30 | Magura (Kalu Ganga) | 4.87 | 🟡 Alert | 432.000 | 🔺 Rising |
| 2026-12-04 01:08:20 | Thalgahagoda (Nilwala Ganga) | 1.45 | 🟡 Alert | 0.000 |  |
| 2026-12-04 00:02:50 | Panadugama (Nilwala Ganga) | 5.35 | 🟡 Alert | -0.214 |  |
| 2026-12-04 00:14:17 | Putupaula (Kalu Ganga) | 1.66 | 🟢 Normal | 0.192 | 🔺 Rising |
| 2026-12-04 01:01:11 | Moragaswewa (Deduru Oya) | 1.46 | 🟢 Normal | 0.091 | 🔺 Rising |
| 2026-12-04 01:06:21 | Manampitiya (Mahaweli Ganga) | 2.54 | 🟢 Normal | 0.088 | 🔺 Rising |
| 2026-12-04 01:06:53 | Baddegama (Gin Ganga) | 2.78 | 🟢 Normal | 0.064 | 🔺 Rising |
| 2026-12-04 00:08:02 | Moraketiya (Walawe Ganga) | 1.50 | 🟢 Normal | 0.045 | 🔺 Rising |
| 2026-12-04 01:02:25 | Giriulla (Maha Oya) | 2.31 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-03 18:00:08 | Weraganthota (Mahaweli Ganga) | -1.58 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-04 01:02:25 | Yaka Wewa (Ma Oya) | 1.10 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-03 23:05:05 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.98 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-04 00:03:37 | Katharagama (Menik Ganga) | 0.02 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-04 01:03:45 | Kithulgala (Kelani Ganga) | 1.69 | 🟢 Normal | 0.000 |  |
| 2026-12-03 18:04:44 | Galgamuwa (Mee Oya) | 0.39 | 🟢 Normal | 0.000 |  |
| 2026-12-04 01:04:10 | Hanwella (Kelani Ganga) | 3.10 | 🟢 Normal | 0.000 |  |
| 2026-12-04 01:01:31 | Ellagawa (Kalu Ganga) | 5.68 | 🟢 Normal | 0.000 |  |
| 2026-12-04 00:10:42 | Dunamale (Aththanagalu Oya) | 3.20 | 🟢 Normal | 0.000 |  |
| 2026-12-04 01:11:53 | Holombuwa (Kelani Ganga) | 0.95 | 🟢 Normal | 0.000 |  |
| 2026-12-04 01:24:03 | Rathnapura (Kalu Ganga) | 2.33 | 🟢 Normal | 0.000 |  |
| 2026-12-04 00:01:05 | Peradeniya (Mahaweli Ganga) | 2.73 | 🟢 Normal | -0.010 |  |
| 2026-12-04 01:01:10 | Kuda Oya (Kirindi Oya) | 1.63 | 🟢 Normal | -0.010 |  |
| 2026-12-04 01:01:59 | Thanamalwila (Kirindi Oya) | 1.32 | 🟢 Normal | -0.010 |  |
| 2026-12-04 01:03:15 | Norwood (Kelani Ganga) | 0.84 | 🟢 Normal | -0.011 |  |
| 2026-12-04 01:00:15 | Wellawaya (Kirindi Oya) | 1.33 | 🟢 Normal | -0.021 |  |
| 2026-12-04 00:10:10 | Urawa (Nilwala Ganga) | 1.10 | 🟢 Normal | -0.027 |  |
| 2026-12-04 01:04:55 | Deraniyagala (Kelani Ganga) | 0.83 | 🟢 Normal | -0.030 |  |
| 2026-12-04 01:02:38 | Nagalagam Street (Kelani Ganga) | 0.73 | 🟢 Normal | -0.031 |  |
| 2026-12-04 01:03:58 | Thaldena (Mahaweli Ganga) | 0.86 | 🟢 Normal | -0.031 |  |
| 2026-12-04 01:04:19 | Nawalapitiya (Mahaweli Ganga) | 1.33 | 🟢 Normal | -0.034 |  |
| 2026-12-04 01:03:31 | Badalgama (Maha Oya) | 3.24 | 🟢 Normal | -0.034 |  |
| 2026-12-04 01:00:40 | Glencourse (Kelani Ganga) | 11.00 | 🟢 Normal | -0.052 |  |
| 2026-12-04 01:16:20 | Pitabeddara (Nilwala Ganga) | 1.78 | 🟢 Normal | -0.058 |  |
| 2026-12-04 01:00:24 | Siyambalanduwa (Heda Oya) | 1.58 | 🟢 Normal | -0.093 |  |
| 2026-12-04 01:05:23 | Padiyathalawa (Maduru Oya) | 1.10 | 🟢 Normal | -0.095 |  |
| 2026-12-03 18:03:03 | Thanthirimale (Malwathu Oya) | 2.32 | 🟢 Normal | -0.142 |  |
| 2026-12-04 01:02:47 | Nakkala (Kumbukkan Oya) | 2.18 | 🟢 Normal | -0.229 |  |
| 2026-12-04 01:01:56 | Horowpothana (Yan Oya) | 3.94 | 🟢 Normal | -0.268 |  |
| 2026-12-04 01:18:49 | Thawalama (Gin Ganga) | 3.90 | 🟢 Normal | -0.275 |  |

## River Water Level Charts by Station

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)