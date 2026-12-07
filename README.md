# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--07_22:16:37-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **336,406 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟠 Manampitiya — Minor Flood; 🟠 Thalgahagoda — Minor Flood; 🟡 Moragaswewa — Alert; 🟡 Horowpothana — Alert; 🟡 Panadugama — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **35** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-07 22:16:37 | Horowpothana (Yan Oya) | 6.47 | 🟡 Alert | 0.017 | 🔺 Rising |
| 2026-12-07 22:09:45 | Manampitiya (Mahaweli Ganga) | 5.29 | 🟠 Minor Flood | 0.035 | 🔺 Rising |
| 2026-12-07 22:08:09 | Thanamalwila (Kirindi Oya) | 1.43 | 🟢 Normal | 0.000 |  |
| 2026-12-07 22:08:08 | Padiyathalawa (Maduru Oya) | 2.00 | 🟢 Normal | 0.000 |  |
| 2026-12-07 22:07:58 | Urawa (Nilwala Ganga) | 1.05 | 🟢 Normal | 0.000 |  |
| 2026-12-07 22:07:17 | Dunamale (Aththanagalu Oya) | 2.32 | 🟢 Normal | 0.018 | 🔺 Rising |
| 2026-12-07 22:07:06 | Katharagama (Menik Ganga) | 0.57 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-07 22:07:02 | Holombuwa (Kelani Ganga) | 1.74 | 🟢 Normal | -0.158 |  |
| 2026-12-07 22:06:52 | Rathnapura (Kalu Ganga) | 1.75 | 🟢 Normal | -0.020 |  |
| 2026-12-07 22:06:39 | Thawalama (Gin Ganga) | 2.19 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-07 22:06:27 | Badalgama (Maha Oya) | 4.65 | 🟢 Normal | 0.148 | 🔺 Rising |
| 2026-12-07 22:06:14 | Pitabeddara (Nilwala Ganga) | 1.80 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-07 22:05:44 | Magura (Kalu Ganga) | 1.90 | 🟢 Normal | -0.009 |  |
| 2026-12-07 22:05:16 | Panadugama (Nilwala Ganga) | 5.65 | 🟡 Alert | -0.022 |  |
| 2026-12-07 22:05:04 | Putupaula (Kalu Ganga) | 0.73 | 🟢 Normal | 0.066 | 🔺 Rising |
| 2026-12-07 22:04:48 | Thaldena (Mahaweli Ganga) | 1.42 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-07 22:04:41 | Baddegama (Gin Ganga) | 2.42 | 🟢 Normal | -0.034 |  |
| 2026-12-07 22:04:14 | Moragaswewa (Deduru Oya) | 4.80 | 🟡 Alert | 0.109 | 🔺 Rising |
| 2026-12-07 22:04:07 | Deraniyagala (Kelani Ganga) | 1.12 | 🟢 Normal | -0.182 |  |
| 2026-12-07 22:04:06 | Peradeniya (Mahaweli Ganga) | 3.74 | 🟢 Normal | -0.053 |  |
| 2026-12-07 22:03:57 | Giriulla (Maha Oya) | 4.27 | 🟢 Normal | -0.133 |  |
| 2026-12-07 22:03:44 | Siyambalanduwa (Heda Oya) | 2.63 | 🟢 Normal | -0.070 |  |
| 2026-12-07 22:03:33 | Nagalagam Street (Kelani Ganga) | 0.55 | 🟢 Normal | 0.130 | 🔺 Rising |
| 2026-12-07 22:03:18 | Yaka Wewa (Ma Oya) | 0.65 | 🟢 Normal | 0.000 |  |
| 2026-12-07 22:02:45 | Kithulgala (Kelani Ganga) | 1.92 | 🟢 Normal | -0.074 |  |
| 2026-12-07 22:02:42 | Ellagawa (Kalu Ganga) | 5.55 | 🟢 Normal | -0.050 |  |
| 2026-12-07 22:02:32 | Hanwella (Kelani Ganga) | 3.03 | 🟢 Normal | 0.109 | 🔺 Rising |
| 2026-12-07 22:02:24 | Norwood (Kelani Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-07 22:02:09 | Nawalapitiya (Mahaweli Ganga) | 1.54 | 🟢 Normal | 0.000 |  |
| 2026-12-07 22:02:07 | Wellawaya (Kirindi Oya) | 1.19 | 🟢 Normal | 0.000 |  |
| 2026-12-07 22:01:39 | Moraketiya (Walawe Ganga) | 2.71 | 🟢 Normal | 0.000 |  |
| 2026-12-07 22:01:16 | Kuda Oya (Kirindi Oya) | 1.71 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-07 22:01:10 | Nakkala (Kumbukkan Oya) | 2.98 | 🟢 Normal | -0.030 |  |
| 2026-12-07 22:00:43 | Glencourse (Kelani Ganga) | 11.68 | 🟢 Normal | 0.085 | 🔺 Rising |
| 2026-12-07 22:00:21 | Thalgahagoda (Nilwala Ganga) | 1.70 | 🟠 Minor Flood | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-07 22:09:45 | Manampitiya (Mahaweli Ganga) | 5.29 | 🟠 Minor Flood | 0.035 | 🔺 Rising |
| 2026-12-07 22:00:21 | Thalgahagoda (Nilwala Ganga) | 1.70 | 🟠 Minor Flood | 0.000 |  |
| 2026-12-07 22:04:14 | Moragaswewa (Deduru Oya) | 4.80 | 🟡 Alert | 0.109 | 🔺 Rising |
| 2026-12-07 22:16:37 | Horowpothana (Yan Oya) | 6.47 | 🟡 Alert | 0.017 | 🔺 Rising |
| 2026-12-07 22:05:16 | Panadugama (Nilwala Ganga) | 5.65 | 🟡 Alert | -0.022 |  |
| 2026-12-07 18:18:38 | Galgamuwa (Mee Oya) | 2.14 | 🟢 Normal | 0.280 | 🔺 Rising |
| 2026-12-07 22:06:27 | Badalgama (Maha Oya) | 4.65 | 🟢 Normal | 0.148 | 🔺 Rising |
| 2026-12-07 22:03:33 | Nagalagam Street (Kelani Ganga) | 0.55 | 🟢 Normal | 0.130 | 🔺 Rising |
| 2026-12-07 22:02:32 | Hanwella (Kelani Ganga) | 3.03 | 🟢 Normal | 0.109 | 🔺 Rising |
| 2026-12-07 22:00:43 | Glencourse (Kelani Ganga) | 11.68 | 🟢 Normal | 0.085 | 🔺 Rising |
| 2026-12-07 22:05:04 | Putupaula (Kalu Ganga) | 0.73 | 🟢 Normal | 0.066 | 🔺 Rising |
| 2026-12-07 18:00:24 | Weraganthota (Mahaweli Ganga) | 3.10 | 🟢 Normal | 0.052 | 🔺 Rising |
| 2026-12-07 22:07:06 | Katharagama (Menik Ganga) | 0.57 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-07 22:06:39 | Thawalama (Gin Ganga) | 2.19 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-07 22:07:17 | Dunamale (Aththanagalu Oya) | 2.32 | 🟢 Normal | 0.018 | 🔺 Rising |
| 2026-12-07 22:01:16 | Kuda Oya (Kirindi Oya) | 1.71 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-07 22:04:48 | Thaldena (Mahaweli Ganga) | 1.42 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-07 22:06:14 | Pitabeddara (Nilwala Ganga) | 1.80 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-07 22:02:07 | Wellawaya (Kirindi Oya) | 1.19 | 🟢 Normal | 0.000 |  |
| 2026-12-07 22:02:09 | Nawalapitiya (Mahaweli Ganga) | 1.54 | 🟢 Normal | 0.000 |  |
| 2026-12-07 22:03:18 | Yaka Wewa (Ma Oya) | 0.65 | 🟢 Normal | 0.000 |  |
| 2026-12-07 22:02:24 | Norwood (Kelani Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-07 22:08:08 | Padiyathalawa (Maduru Oya) | 2.00 | 🟢 Normal | 0.000 |  |
| 2026-12-07 22:01:39 | Moraketiya (Walawe Ganga) | 2.71 | 🟢 Normal | 0.000 |  |
| 2026-12-07 22:07:58 | Urawa (Nilwala Ganga) | 1.05 | 🟢 Normal | 0.000 |  |
| 2026-12-07 22:08:09 | Thanamalwila (Kirindi Oya) | 1.43 | 🟢 Normal | 0.000 |  |
| 2026-12-07 22:05:44 | Magura (Kalu Ganga) | 1.90 | 🟢 Normal | -0.009 |  |
| 2026-12-07 18:01:47 | Thanthirimale (Malwathu Oya) | 1.81 | 🟢 Normal | -0.020 |  |
| 2026-12-07 21:11:35 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.10 | 🟢 Normal | -0.020 |  |
| 2026-12-07 22:06:52 | Rathnapura (Kalu Ganga) | 1.75 | 🟢 Normal | -0.020 |  |
| 2026-12-07 22:01:10 | Nakkala (Kumbukkan Oya) | 2.98 | 🟢 Normal | -0.030 |  |
| 2026-12-07 22:04:41 | Baddegama (Gin Ganga) | 2.42 | 🟢 Normal | -0.034 |  |
| 2026-12-07 22:02:42 | Ellagawa (Kalu Ganga) | 5.55 | 🟢 Normal | -0.050 |  |
| 2026-12-07 22:04:06 | Peradeniya (Mahaweli Ganga) | 3.74 | 🟢 Normal | -0.053 |  |
| 2026-12-07 22:03:44 | Siyambalanduwa (Heda Oya) | 2.63 | 🟢 Normal | -0.070 |  |
| 2026-12-07 22:02:45 | Kithulgala (Kelani Ganga) | 1.92 | 🟢 Normal | -0.074 |  |
| 2026-12-07 22:03:57 | Giriulla (Maha Oya) | 4.27 | 🟢 Normal | -0.133 |  |
| 2026-12-07 22:07:02 | Holombuwa (Kelani Ganga) | 1.74 | 🟢 Normal | -0.158 |  |
| 2026-12-07 22:04:07 | Deraniyagala (Kelani Ganga) | 1.12 | 🟢 Normal | -0.182 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)