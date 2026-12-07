# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--07_23:33:24-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **336,440 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟠 Manampitiya — Minor Flood; 🟠 Thalgahagoda — Minor Flood; 🟡 Moragaswewa — Alert; 🟡 Horowpothana — Alert; 🟡 Panadugama — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **34** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-07 23:33:24 | Urawa (Nilwala Ganga) | 1.05 | 🟢 Normal | 0.000 |  |
| 2026-12-07 23:18:10 | Ellagawa (Kalu Ganga) | 5.55 | 🟢 Normal | 0.000 |  |
| 2026-12-07 23:13:08 | Katharagama (Menik Ganga) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-07 23:11:27 | Nawalapitiya (Mahaweli Ganga) | 1.53 | 🟢 Normal | -0.009 |  |
| 2026-12-07 23:10:10 | Padiyathalawa (Maduru Oya) | 1.80 | 🟢 Normal | -0.193 |  |
| 2026-12-07 23:10:02 | Putupaula (Kalu Ganga) | 0.80 | 🟢 Normal | 0.065 | 🔺 Rising |
| 2026-12-07 23:07:15 | Holombuwa (Kelani Ganga) | 1.66 | 🟢 Normal | -0.080 |  |
| 2026-12-07 23:06:38 | Pitabeddara (Nilwala Ganga) | 1.80 | 🟢 Normal | 0.000 |  |
| 2026-12-07 23:06:33 | Thanamalwila (Kirindi Oya) | 1.44 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-07 23:06:20 | Manampitiya (Mahaweli Ganga) | 5.29 | 🟠 Minor Flood | 0.000 |  |
| 2026-12-07 23:05:50 | Nagalagam Street (Kelani Ganga) | 0.70 | 🟢 Normal | 0.147 | 🔺 Rising |
| 2026-12-07 23:05:49 | Baddegama (Gin Ganga) | 2.40 | 🟢 Normal | -0.020 |  |
| 2026-12-07 23:05:42 | Thawalama (Gin Ganga) | 2.18 | 🟢 Normal | -0.010 |  |
| 2026-12-07 23:05:39 | Thaldena (Mahaweli Ganga) | 1.40 | 🟢 Normal | -0.020 |  |
| 2026-12-07 23:05:26 | Badalgama (Maha Oya) | 4.71 | 🟢 Normal | 0.061 | 🔺 Rising |
| 2026-12-07 23:05:23 | Giriulla (Maha Oya) | 4.27 | 🟢 Normal | 0.000 |  |
| 2026-12-07 23:04:39 | Moragaswewa (Deduru Oya) | 4.86 | 🟡 Alert | 0.060 | 🔺 Rising |
| 2026-12-07 23:04:21 | Glencourse (Kelani Ganga) | 11.55 | 🟢 Normal | -0.123 |  |
| 2026-12-07 23:04:01 | Norwood (Kelani Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-07 23:03:39 | Magura (Kalu Ganga) | 1.89 | 🟢 Normal | -0.010 |  |
| 2026-12-07 23:03:38 | Deraniyagala (Kelani Ganga) | 0.98 | 🟢 Normal | -0.141 |  |
| 2026-12-07 23:03:30 | Rathnapura (Kalu Ganga) | 1.75 | 🟢 Normal | 0.000 |  |
| 2026-12-07 23:03:15 | Thalgahagoda (Nilwala Ganga) | 1.70 | 🟠 Minor Flood | 0.000 |  |
| 2026-12-07 23:02:44 | Moraketiya (Walawe Ganga) | 2.70 | 🟢 Normal | -0.010 |  |
| 2026-12-07 23:02:30 | Kithulgala (Kelani Ganga) | 1.92 | 🟢 Normal | 0.000 |  |
| 2026-12-07 23:02:16 | Horowpothana (Yan Oya) | 6.51 | 🟡 Alert | 0.053 | 🔺 Rising |
| 2026-12-07 23:02:12 | Hanwella (Kelani Ganga) | 3.14 | 🟢 Normal | 0.111 | 🔺 Rising |
| 2026-12-07 23:02:08 | Siyambalanduwa (Heda Oya) | 2.54 | 🟢 Normal | -0.092 |  |
| 2026-12-07 23:01:55 | Dunamale (Aththanagalu Oya) | 2.32 | 🟢 Normal | 0.000 |  |
| 2026-12-07 23:01:53 | Peradeniya (Mahaweli Ganga) | 3.70 | 🟢 Normal | -0.042 |  |
| 2026-12-07 23:01:07 | Kuda Oya (Kirindi Oya) | 1.71 | 🟢 Normal | 0.000 |  |
| 2026-12-07 23:00:46 | Yaka Wewa (Ma Oya) | 0.65 | 🟢 Normal | 0.000 |  |
| 2026-12-07 23:00:34 | Nakkala (Kumbukkan Oya) | 0.95 | 🟢 Normal | -2.051 |  |
| 2026-12-07 22:59:31 | Thalgahagoda (Nilwala Ganga) | 1.70 | 🟠 Minor Flood | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-07 23:06:20 | Manampitiya (Mahaweli Ganga) | 5.29 | 🟠 Minor Flood | 0.000 |  |
| 2026-12-07 23:03:15 | Thalgahagoda (Nilwala Ganga) | 1.70 | 🟠 Minor Flood | 0.000 |  |
| 2026-12-07 23:04:39 | Moragaswewa (Deduru Oya) | 4.86 | 🟡 Alert | 0.060 | 🔺 Rising |
| 2026-12-07 23:02:16 | Horowpothana (Yan Oya) | 6.51 | 🟡 Alert | 0.053 | 🔺 Rising |
| 2026-12-07 22:05:16 | Panadugama (Nilwala Ganga) | 5.65 | 🟡 Alert | -0.022 |  |
| 2026-12-07 18:18:38 | Galgamuwa (Mee Oya) | 2.14 | 🟢 Normal | 0.280 | 🔺 Rising |
| 2026-12-07 23:05:50 | Nagalagam Street (Kelani Ganga) | 0.70 | 🟢 Normal | 0.147 | 🔺 Rising |
| 2026-12-07 23:02:12 | Hanwella (Kelani Ganga) | 3.14 | 🟢 Normal | 0.111 | 🔺 Rising |
| 2026-12-07 23:10:02 | Putupaula (Kalu Ganga) | 0.80 | 🟢 Normal | 0.065 | 🔺 Rising |
| 2026-12-07 23:05:26 | Badalgama (Maha Oya) | 4.71 | 🟢 Normal | 0.061 | 🔺 Rising |
| 2026-12-07 18:00:24 | Weraganthota (Mahaweli Ganga) | 3.10 | 🟢 Normal | 0.052 | 🔺 Rising |
| 2026-12-07 23:06:33 | Thanamalwila (Kirindi Oya) | 1.44 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-07 23:02:30 | Kithulgala (Kelani Ganga) | 1.92 | 🟢 Normal | 0.000 |  |
| 2026-12-07 22:02:07 | Wellawaya (Kirindi Oya) | 1.19 | 🟢 Normal | 0.000 |  |
| 2026-12-07 23:00:46 | Yaka Wewa (Ma Oya) | 0.65 | 🟢 Normal | 0.000 |  |
| 2026-12-07 23:05:23 | Giriulla (Maha Oya) | 4.27 | 🟢 Normal | 0.000 |  |
| 2026-12-07 23:06:38 | Pitabeddara (Nilwala Ganga) | 1.80 | 🟢 Normal | 0.000 |  |
| 2026-12-07 23:04:01 | Norwood (Kelani Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-07 23:18:10 | Ellagawa (Kalu Ganga) | 5.55 | 🟢 Normal | 0.000 |  |
| 2026-12-07 23:01:55 | Dunamale (Aththanagalu Oya) | 2.32 | 🟢 Normal | 0.000 |  |
| 2026-12-07 23:13:08 | Katharagama (Menik Ganga) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-07 23:03:30 | Rathnapura (Kalu Ganga) | 1.75 | 🟢 Normal | 0.000 |  |
| 2026-12-07 23:33:24 | Urawa (Nilwala Ganga) | 1.05 | 🟢 Normal | 0.000 |  |
| 2026-12-07 23:01:07 | Kuda Oya (Kirindi Oya) | 1.71 | 🟢 Normal | 0.000 |  |
| 2026-12-07 23:11:27 | Nawalapitiya (Mahaweli Ganga) | 1.53 | 🟢 Normal | -0.009 |  |
| 2026-12-07 23:02:44 | Moraketiya (Walawe Ganga) | 2.70 | 🟢 Normal | -0.010 |  |
| 2026-12-07 23:05:42 | Thawalama (Gin Ganga) | 2.18 | 🟢 Normal | -0.010 |  |
| 2026-12-07 23:03:39 | Magura (Kalu Ganga) | 1.89 | 🟢 Normal | -0.010 |  |
| 2026-12-07 23:05:49 | Baddegama (Gin Ganga) | 2.40 | 🟢 Normal | -0.020 |  |
| 2026-12-07 23:05:39 | Thaldena (Mahaweli Ganga) | 1.40 | 🟢 Normal | -0.020 |  |
| 2026-12-07 18:01:47 | Thanthirimale (Malwathu Oya) | 1.81 | 🟢 Normal | -0.020 |  |
| 2026-12-07 21:11:35 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.10 | 🟢 Normal | -0.020 |  |
| 2026-12-07 23:01:53 | Peradeniya (Mahaweli Ganga) | 3.70 | 🟢 Normal | -0.042 |  |
| 2026-12-07 23:07:15 | Holombuwa (Kelani Ganga) | 1.66 | 🟢 Normal | -0.080 |  |
| 2026-12-07 23:02:08 | Siyambalanduwa (Heda Oya) | 2.54 | 🟢 Normal | -0.092 |  |
| 2026-12-07 23:04:21 | Glencourse (Kelani Ganga) | 11.55 | 🟢 Normal | -0.123 |  |
| 2026-12-07 23:03:38 | Deraniyagala (Kelani Ganga) | 0.98 | 🟢 Normal | -0.141 |  |
| 2026-12-07 23:10:10 | Padiyathalawa (Maduru Oya) | 1.80 | 🟢 Normal | -0.193 |  |
| 2026-12-07 23:00:34 | Nakkala (Kumbukkan Oya) | 0.95 | 🟢 Normal | -2.051 |  |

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

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)