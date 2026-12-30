# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--30_17:02:55-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **356,790 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Moraketiya — Alert; 🟡 Manampitiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **11** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-30 17:02:55 | Norwood (Kelani Ganga) | 1.23 | 🟢 Normal | -0.075 |  |
| 2026-12-30 17:02:47 | Moragaswewa (Deduru Oya) | 1.00 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-30 17:02:47 | Dunamale (Aththanagalu Oya) | 1.23 | 🟢 Normal | -0.135 |  |
| 2026-12-30 17:02:28 | Siyambalanduwa (Heda Oya) | 1.91 | 🟢 Normal | -0.061 |  |
| 2026-12-30 17:02:06 | Moraketiya (Walawe Ganga) | 3.75 | 🟡 Alert | 0.000 |  |
| 2026-12-30 17:02:00 | Pitabeddara (Nilwala Ganga) | 0.77 | 🟢 Normal | 0.000 |  |
| 2026-12-30 17:01:41 | Wellawaya (Kirindi Oya) | 1.50 | 🟢 Normal | -0.051 |  |
| 2026-12-30 17:01:30 | Thanamalwila (Kirindi Oya) | 1.95 | 🟢 Normal | -0.050 |  |
| 2026-12-30 17:01:15 | Nawalapitiya (Mahaweli Ganga) | 1.17 | 🟢 Normal | -0.020 |  |
| 2026-12-30 17:01:11 | Baddegama (Gin Ganga) | 1.35 | 🟢 Normal | -0.011 |  |
| 2026-12-30 17:00:16 | Nakkala (Kumbukkan Oya) | 1.87 | 🟢 Normal | -0.020 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-30 17:02:06 | Moraketiya (Walawe Ganga) | 3.75 | 🟡 Alert | 0.000 |  |
| 2026-12-30 16:09:49 | Manampitiya (Mahaweli Ganga) | 3.56 | 🟡 Alert | -0.018 |  |
| 2026-12-30 16:00:12 | Weraganthota (Mahaweli Ganga) | 0.10 | 🟢 Normal | 0.205 | 🔺 Rising |
| 2026-12-30 16:05:04 | Nagalagam Street (Kelani Ganga) | 0.46 | 🟢 Normal | 0.117 | 🔺 Rising |
| 2026-12-30 16:02:43 | Putupaula (Kalu Ganga) | 0.53 | 🟢 Normal | 0.071 | 🔺 Rising |
| 2026-12-30 16:02:26 | Katharagama (Menik Ganga) | 0.94 | 🟢 Normal | 0.058 | 🔺 Rising |
| 2026-12-30 16:06:14 | Deraniyagala (Kelani Ganga) | 0.55 | 🟢 Normal | 0.047 | 🔺 Rising |
| 2026-12-30 16:03:22 | Ellagawa (Kalu Ganga) | 5.37 | 🟢 Normal | 0.041 | 🔺 Rising |
| 2026-12-30 16:15:37 | Horowpothana (Yan Oya) | 3.10 | 🟢 Normal | 0.024 | 🔺 Rising |
| 2026-12-30 16:04:41 | Magura (Kalu Ganga) | 1.65 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-30 16:06:48 | Glencourse (Kelani Ganga) | 9.51 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-30 17:02:47 | Moragaswewa (Deduru Oya) | 1.00 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-30 16:03:24 | Kithulgala (Kelani Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-30 16:05:46 | Galgamuwa (Mee Oya) | 0.62 | 🟢 Normal | 0.000 |  |
| 2026-12-30 17:02:00 | Pitabeddara (Nilwala Ganga) | 0.77 | 🟢 Normal | 0.000 |  |
| 2026-12-30 16:05:53 | Rathnapura (Kalu Ganga) | 2.55 | 🟢 Normal | 0.000 |  |
| 2026-12-30 16:15:09 | Urawa (Nilwala Ganga) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-30 16:04:36 | Yaka Wewa (Ma Oya) | 0.62 | 🟢 Normal | -0.009 |  |
| 2026-12-30 17:01:11 | Baddegama (Gin Ganga) | 1.35 | 🟢 Normal | -0.011 |  |
| 2026-12-30 16:07:50 | Thawalama (Gin Ganga) | 1.59 | 🟢 Normal | -0.019 |  |
| 2026-12-30 17:00:16 | Nakkala (Kumbukkan Oya) | 1.87 | 🟢 Normal | -0.020 |  |
| 2026-12-30 17:01:15 | Nawalapitiya (Mahaweli Ganga) | 1.17 | 🟢 Normal | -0.020 |  |
| 2026-12-30 16:00:58 | Thanthirimale (Malwathu Oya) | 1.51 | 🟢 Normal | -0.020 |  |
| 2026-12-30 16:05:22 | Padiyathalawa (Maduru Oya) | 1.56 | 🟢 Normal | -0.021 |  |
| 2026-12-30 16:06:45 | Panadugama (Nilwala Ganga) | 3.23 | 🟢 Normal | -0.021 |  |
| 2026-12-30 16:08:35 | Holombuwa (Kelani Ganga) | 0.55 | 🟢 Normal | -0.028 |  |
| 2026-12-30 16:08:39 | Peradeniya (Mahaweli Ganga) | 2.05 | 🟢 Normal | -0.046 |  |
| 2026-12-30 16:05:46 | Thalgahagoda (Nilwala Ganga) | 0.50 | 🟢 Normal | -0.048 |  |
| 2026-12-30 17:01:30 | Thanamalwila (Kirindi Oya) | 1.95 | 🟢 Normal | -0.050 |  |
| 2026-12-30 17:01:41 | Wellawaya (Kirindi Oya) | 1.50 | 🟢 Normal | -0.051 |  |
| 2026-12-30 16:02:02 | Kuda Oya (Kirindi Oya) | 1.85 | 🟢 Normal | -0.060 |  |
| 2026-12-30 17:02:28 | Siyambalanduwa (Heda Oya) | 1.91 | 🟢 Normal | -0.061 |  |
| 2026-12-30 16:03:47 | Giriulla (Maha Oya) | 1.44 | 🟢 Normal | -0.069 |  |
| 2026-12-30 16:07:52 | Badalgama (Maha Oya) | 2.93 | 🟢 Normal | -0.069 |  |
| 2026-12-30 16:02:57 | Thaldena (Mahaweli Ganga) | 1.63 | 🟢 Normal | -0.075 |  |
| 2026-12-30 16:07:23 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.40 | 🟢 Normal | -0.075 |  |
| 2026-12-30 17:02:55 | Norwood (Kelani Ganga) | 1.23 | 🟢 Normal | -0.075 |  |
| 2026-12-30 16:02:31 | Hanwella (Kelani Ganga) | 1.60 | 🟢 Normal | -0.091 |  |
| 2026-12-30 17:02:47 | Dunamale (Aththanagalu Oya) | 1.23 | 🟢 Normal | -0.135 |  |

## River Water Level Charts by Station

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)