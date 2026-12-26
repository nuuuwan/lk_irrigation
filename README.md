# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--26_05:18:35-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **352,759 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Manampitiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **37** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-26 05:18:35 | Manampitiya (Mahaweli Ganga) | 3.85 | 🟡 Alert | -57.600 |  |
| 2026-12-26 05:17:23 | Baddegama (Gin Ganga) | 2.18 | 🟢 Normal | 108.000 | 🔺 Rising |
| 2026-12-26 05:17:22 | Baddegama (Gin Ganga) | 2.15 | 🟢 Normal | 108.000 | 🔺 Rising |
| 2026-12-26 05:16:30 | Manampitiya (Mahaweli Ganga) | 5.85 | 🟠 Minor Flood | -57.600 |  |
| 2026-12-26 05:11:46 | Moraketiya (Walawe Ganga) | 1.02 | 🟢 Normal | -0.027 |  |
| 2026-12-26 05:11:44 | Katharagama (Menik Ganga) | 0.28 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-26 05:11:44 | Nagalagam Street (Kelani Ganga) | 0.37 | 🟢 Normal | -0.053 |  |
| 2026-12-26 05:10:30 | Rathnapura (Kalu Ganga) | 2.05 | 🟢 Normal | -0.097 |  |
| 2026-12-26 05:10:14 | Panadugama (Nilwala Ganga) | 4.03 | 🟢 Normal | 0.085 | 🔺 Rising |
| 2026-12-26 05:09:25 | Putupaula (Kalu Ganga) | 0.82 | 🟢 Normal | 0.064 | 🔺 Rising |
| 2026-12-26 05:08:54 | Hanwella (Kelani Ganga) | 0.90 | 🟢 Normal | 0.053 | 🔺 Rising |
| 2026-12-26 05:08:19 | Ellagawa (Kalu Ganga) | 5.07 | 🟢 Normal | 54.000 | 🔺 Rising |
| 2026-12-26 05:08:17 | Ellagawa (Kalu Ganga) | 5.04 | 🟢 Normal | 54.000 | 🔺 Rising |
| 2026-12-26 05:07:48 | Kuda Oya (Kirindi Oya) | 1.45 | 🟢 Normal | 0.018 | 🔺 Rising |
| 2026-12-26 05:06:57 | Thanamalwila (Kirindi Oya) | 1.45 | 🟢 Normal | 0.000 |  |
| 2026-12-26 05:06:18 | Peradeniya (Mahaweli Ganga) | 2.00 | 🟢 Normal | -0.053 |  |
| 2026-12-26 05:05:43 | Badalgama (Maha Oya) | 2.40 | 🟢 Normal | 0.000 |  |
| 2026-12-26 05:05:35 | Norwood (Kelani Ganga) | 0.70 | 🟢 Normal | 0.000 |  |
| 2026-12-26 05:05:34 | Norwood (Kelani Ganga) | 0.70 | 🟢 Normal | 0.000 |  |
| 2026-12-26 05:05:17 | Nakkala (Kumbukkan Oya) | 1.87 | 🟢 Normal | -0.067 |  |
| 2026-12-26 05:05:11 | Magura (Kalu Ganga) | 2.63 | 🟢 Normal | 0.074 | 🔺 Rising |
| 2026-12-26 05:05:10 | Urawa (Nilwala Ganga) | 1.18 | 🟢 Normal | -0.062 |  |
| 2026-12-26 05:04:16 | Pitabeddara (Nilwala Ganga) | 1.17 | 🟢 Normal | 0.024 | 🔺 Rising |
| 2026-12-26 05:04:09 | Deraniyagala (Kelani Ganga) | 0.48 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-26 05:03:54 | Glencourse (Kelani Ganga) | 9.28 | 🟢 Normal | -0.028 |  |
| 2026-12-26 05:03:48 | Siyambalanduwa (Heda Oya) | 3.07 | 🟢 Normal | 0.460 | 🔺 Rising |
| 2026-12-26 05:03:40 | Thawalama (Gin Ganga) | 1.93 | 🟢 Normal | -0.023 |  |
| 2026-12-26 05:03:37 | Nawalapitiya (Mahaweli Ganga) | 1.15 | 🟢 Normal | -0.020 |  |
| 2026-12-26 05:03:04 | Giriulla (Maha Oya) | 1.30 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-26 05:02:51 | Horowpothana (Yan Oya) | 2.26 | 🟢 Normal | 0.000 |  |
| 2026-12-26 05:02:39 | Padiyathalawa (Maduru Oya) | 2.40 | 🟢 Normal | -0.099 |  |
| 2026-12-26 05:02:38 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-26 05:02:26 | Wellawaya (Kirindi Oya) | 1.40 | 🟢 Normal | -0.010 |  |
| 2026-12-26 05:02:14 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.65 | 🟢 Normal | 0.055 | 🔺 Rising |
| 2026-12-26 05:01:15 | Moragaswewa (Deduru Oya) | 1.22 | 🟢 Normal | -0.030 |  |
| 2026-12-26 05:01:14 | Thaldena (Mahaweli Ganga) | 0.98 | 🟢 Normal | -0.154 |  |
| 2026-12-26 05:00:42 | Holombuwa (Kelani Ganga) | 0.50 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-26 05:18:35 | Manampitiya (Mahaweli Ganga) | 3.85 | 🟡 Alert | -57.600 |  |
| 2026-12-26 05:17:23 | Baddegama (Gin Ganga) | 2.18 | 🟢 Normal | 108.000 | 🔺 Rising |
| 2026-12-26 05:08:19 | Ellagawa (Kalu Ganga) | 5.07 | 🟢 Normal | 54.000 | 🔺 Rising |
| 2026-12-26 05:03:48 | Siyambalanduwa (Heda Oya) | 3.07 | 🟢 Normal | 0.460 | 🔺 Rising |
| 2026-12-26 04:19:03 | Thalgahagoda (Nilwala Ganga) | 0.98 | 🟢 Normal | 0.086 | 🔺 Rising |
| 2026-12-26 05:10:14 | Panadugama (Nilwala Ganga) | 4.03 | 🟢 Normal | 0.085 | 🔺 Rising |
| 2026-12-26 05:05:11 | Magura (Kalu Ganga) | 2.63 | 🟢 Normal | 0.074 | 🔺 Rising |
| 2026-12-26 05:09:25 | Putupaula (Kalu Ganga) | 0.82 | 🟢 Normal | 0.064 | 🔺 Rising |
| 2026-12-25 18:05:02 | Weraganthota (Mahaweli Ganga) | 1.34 | 🟢 Normal | 0.056 | 🔺 Rising |
| 2026-12-26 05:02:14 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.65 | 🟢 Normal | 0.055 | 🔺 Rising |
| 2026-12-26 05:08:54 | Hanwella (Kelani Ganga) | 0.90 | 🟢 Normal | 0.053 | 🔺 Rising |
| 2026-12-26 05:04:16 | Pitabeddara (Nilwala Ganga) | 1.17 | 🟢 Normal | 0.024 | 🔺 Rising |
| 2026-12-26 05:04:09 | Deraniyagala (Kelani Ganga) | 0.48 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-26 05:03:04 | Giriulla (Maha Oya) | 1.30 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-26 05:07:48 | Kuda Oya (Kirindi Oya) | 1.45 | 🟢 Normal | 0.018 | 🔺 Rising |
| 2026-12-26 05:11:44 | Katharagama (Menik Ganga) | 0.28 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-26 04:02:21 | Kithulgala (Kelani Ganga) | 1.56 | 🟢 Normal | 0.000 |  |
| 2026-12-26 05:02:38 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-26 05:02:51 | Horowpothana (Yan Oya) | 2.26 | 🟢 Normal | 0.000 |  |
| 2026-12-25 18:05:12 | Galgamuwa (Mee Oya) | 0.27 | 🟢 Normal | 0.000 |  |
| 2026-12-26 05:05:35 | Norwood (Kelani Ganga) | 0.70 | 🟢 Normal | 0.000 |  |
| 2026-12-26 04:02:14 | Dunamale (Aththanagalu Oya) | 0.94 | 🟢 Normal | 0.000 |  |
| 2026-12-26 05:05:43 | Badalgama (Maha Oya) | 2.40 | 🟢 Normal | 0.000 |  |
| 2026-12-26 05:00:42 | Holombuwa (Kelani Ganga) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-12-25 18:00:48 | Thanthirimale (Malwathu Oya) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-26 05:06:57 | Thanamalwila (Kirindi Oya) | 1.45 | 🟢 Normal | 0.000 |  |
| 2026-12-26 05:02:26 | Wellawaya (Kirindi Oya) | 1.40 | 🟢 Normal | -0.010 |  |
| 2026-12-26 05:03:37 | Nawalapitiya (Mahaweli Ganga) | 1.15 | 🟢 Normal | -0.020 |  |
| 2026-12-26 05:03:40 | Thawalama (Gin Ganga) | 1.93 | 🟢 Normal | -0.023 |  |
| 2026-12-26 05:11:46 | Moraketiya (Walawe Ganga) | 1.02 | 🟢 Normal | -0.027 |  |
| 2026-12-26 05:03:54 | Glencourse (Kelani Ganga) | 9.28 | 🟢 Normal | -0.028 |  |
| 2026-12-26 05:01:15 | Moragaswewa (Deduru Oya) | 1.22 | 🟢 Normal | -0.030 |  |
| 2026-12-26 05:11:44 | Nagalagam Street (Kelani Ganga) | 0.37 | 🟢 Normal | -0.053 |  |
| 2026-12-26 05:06:18 | Peradeniya (Mahaweli Ganga) | 2.00 | 🟢 Normal | -0.053 |  |
| 2026-12-26 05:05:10 | Urawa (Nilwala Ganga) | 1.18 | 🟢 Normal | -0.062 |  |
| 2026-12-26 05:05:17 | Nakkala (Kumbukkan Oya) | 1.87 | 🟢 Normal | -0.067 |  |
| 2026-12-26 05:10:30 | Rathnapura (Kalu Ganga) | 2.05 | 🟢 Normal | -0.097 |  |
| 2026-12-26 05:02:39 | Padiyathalawa (Maduru Oya) | 2.40 | 🟢 Normal | -0.099 |  |
| 2026-12-26 05:01:14 | Thaldena (Mahaweli Ganga) | 0.98 | 🟢 Normal | -0.154 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)