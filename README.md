# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--06_21:02:48-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **335,435 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Panadugama — Alert; 🟡 Manampitiya — Alert; 🟡 Thalgahagoda — Alert; 🟡 Urawa — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **12** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-06 21:02:48 | Moragaswewa (Deduru Oya) | 4.19 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-06 21:02:36 | Magura (Kalu Ganga) | 2.12 | 🟢 Normal | 0.041 | 🔺 Rising |
| 2026-12-06 21:02:26 | Glencourse (Kelani Ganga) | 10.47 | 🟢 Normal | 0.383 | 🔺 Rising |
| 2026-12-06 21:02:24 | Kuda Oya (Kirindi Oya) | 1.58 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-06 21:02:10 | Nawalapitiya (Mahaweli Ganga) | 1.65 | 🟢 Normal | -0.051 |  |
| 2026-12-06 21:02:09 | Giriulla (Maha Oya) | 1.94 | 🟢 Normal | 0.050 | 🔺 Rising |
| 2026-12-06 21:02:04 | Nakkala (Kumbukkan Oya) | 1.67 | 🟢 Normal | 0.127 | 🔺 Rising |
| 2026-12-06 21:01:28 | Yaka Wewa (Ma Oya) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-06 21:01:23 | Manampitiya (Mahaweli Ganga) | 4.24 | 🟡 Alert | 0.031 | 🔺 Rising |
| 2026-12-06 21:01:18 | Panadugama (Nilwala Ganga) | 5.90 | 🟡 Alert | 0.122 | 🔺 Rising |
| 2026-12-06 20:26:36 | Ellagawa (Kalu Ganga) | 5.45 | 🟢 Normal | 0.072 | 🔺 Rising |
| 2026-12-06 20:20:02 | Horowpothana (Yan Oya) | 5.90 | 🟢 Normal | 0.047 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-06 21:01:18 | Panadugama (Nilwala Ganga) | 5.90 | 🟡 Alert | 0.122 | 🔺 Rising |
| 2026-12-06 21:01:23 | Manampitiya (Mahaweli Ganga) | 4.24 | 🟡 Alert | 0.031 | 🔺 Rising |
| 2026-12-06 20:09:13 | Thalgahagoda (Nilwala Ganga) | 1.46 | 🟡 Alert | 0.000 |  |
| 2026-12-06 20:05:22 | Urawa (Nilwala Ganga) | 2.90 | 🟡 Alert | -0.161 |  |
| 2026-12-06 18:02:00 | Weraganthota (Mahaweli Ganga) | 1.65 | 🟢 Normal | 0.921 | 🔺 Rising |
| 2026-12-06 21:02:26 | Glencourse (Kelani Ganga) | 10.47 | 🟢 Normal | 0.383 | 🔺 Rising |
| 2026-12-06 20:03:12 | Pitabeddara (Nilwala Ganga) | 3.55 | 🟢 Normal | 0.249 | 🔺 Rising |
| 2026-12-06 20:10:28 | Thawalama (Gin Ganga) | 2.46 | 🟢 Normal | 0.144 | 🔺 Rising |
| 2026-12-06 20:01:57 | Siyambalanduwa (Heda Oya) | 2.28 | 🟢 Normal | 0.133 | 🔺 Rising |
| 2026-12-06 21:02:04 | Nakkala (Kumbukkan Oya) | 1.67 | 🟢 Normal | 0.127 | 🔺 Rising |
| 2026-12-06 20:05:57 | Rathnapura (Kalu Ganga) | 2.45 | 🟢 Normal | 0.119 | 🔺 Rising |
| 2026-12-06 20:02:26 | Baddegama (Gin Ganga) | 2.28 | 🟢 Normal | 0.115 | 🔺 Rising |
| 2026-12-06 20:06:42 | Nagalagam Street (Kelani Ganga) | 0.46 | 🟢 Normal | 0.088 | 🔺 Rising |
| 2026-12-06 20:26:36 | Ellagawa (Kalu Ganga) | 5.45 | 🟢 Normal | 0.072 | 🔺 Rising |
| 2026-12-06 21:02:09 | Giriulla (Maha Oya) | 1.94 | 🟢 Normal | 0.050 | 🔺 Rising |
| 2026-12-06 20:20:02 | Horowpothana (Yan Oya) | 5.90 | 🟢 Normal | 0.047 | 🔺 Rising |
| 2026-12-06 21:02:36 | Magura (Kalu Ganga) | 2.12 | 🟢 Normal | 0.041 | 🔺 Rising |
| 2026-12-06 21:02:48 | Moragaswewa (Deduru Oya) | 4.19 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-06 20:02:43 | Dunamale (Aththanagalu Oya) | 1.98 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-06 21:02:24 | Kuda Oya (Kirindi Oya) | 1.58 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-06 21:01:28 | Yaka Wewa (Ma Oya) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-06 20:03:45 | Moraketiya (Walawe Ganga) | 1.80 | 🟢 Normal | 0.000 |  |
| 2026-12-06 20:07:19 | Katharagama (Menik Ganga) | -0.01 | 🟢 Normal | 0.000 |  |
| 2026-12-06 20:07:31 | Badalgama (Maha Oya) | 3.04 | 🟢 Normal | 0.000 |  |
| 2026-12-06 20:10:14 | Holombuwa (Kelani Ganga) | 1.66 | 🟢 Normal | 0.000 |  |
| 2026-12-06 18:14:00 | Thanthirimale (Malwathu Oya) | 2.08 | 🟢 Normal | 0.000 |  |
| 2026-12-06 20:04:29 | Thanamalwila (Kirindi Oya) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-06 20:04:13 | Wellawaya (Kirindi Oya) | 1.12 | 🟢 Normal | -0.010 |  |
| 2026-12-06 20:02:58 | Kithulgala (Kelani Ganga) | 1.89 | 🟢 Normal | -0.010 |  |
| 2026-12-06 20:06:26 | Norwood (Kelani Ganga) | 1.01 | 🟢 Normal | -0.010 |  |
| 2026-12-06 20:03:42 | Hanwella (Kelani Ganga) | 1.60 | 🟢 Normal | -0.010 |  |
| 2026-12-06 17:08:27 | Galgamuwa (Mee Oya) | 0.73 | 🟢 Normal | -0.018 |  |
| 2026-12-06 20:07:09 | Putupaula (Kalu Ganga) | 0.78 | 🟢 Normal | -0.019 |  |
| 2026-12-06 20:05:03 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.34 | 🟢 Normal | -0.022 |  |
| 2026-12-06 20:03:47 | Thaldena (Mahaweli Ganga) | 1.45 | 🟢 Normal | -0.034 |  |
| 2026-12-06 20:03:50 | Peradeniya (Mahaweli Ganga) | 4.20 | 🟢 Normal | -0.040 |  |
| 2026-12-06 21:02:10 | Nawalapitiya (Mahaweli Ganga) | 1.65 | 🟢 Normal | -0.051 |  |
| 2026-12-06 20:03:24 | Padiyathalawa (Maduru Oya) | 3.00 | 🟢 Normal | -0.053 |  |
| 2026-12-06 20:02:47 | Deraniyagala (Kelani Ganga) | 1.42 | 🟢 Normal | -0.069 |  |

## River Water Level Charts by Station

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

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

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)