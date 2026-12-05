# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--05_22:33:16-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **334,596 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Manampitiya — Alert; 🟡 Panadugama — Alert; 🟡 Padiyathalawa — Alert; 🟡 Thalgahagoda — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **36** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-05 22:33:16 | Moragaswewa (Deduru Oya) | 2.70 | 🟢 Normal | 0.027 | 🔺 Rising |
| 2026-12-05 22:18:35 | Nawalapitiya (Mahaweli Ganga) | 1.15 | 🟢 Normal | 0.016 | 🔺 Rising |
| 2026-12-05 22:17:23 | Horowpothana (Yan Oya) | 3.92 | 🟢 Normal | 0.085 | 🔺 Rising |
| 2026-12-05 22:15:27 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.74 | 🟢 Normal | -0.025 |  |
| 2026-12-05 22:10:21 | Ellagawa (Kalu Ganga) | 5.04 | 🟢 Normal | -0.041 |  |
| 2026-12-05 22:09:34 | Kithulgala (Kelani Ganga) | 1.67 | 🟢 Normal | 0.000 |  |
| 2026-12-05 22:09:07 | Magura (Kalu Ganga) | 2.35 | 🟢 Normal | -0.048 |  |
| 2026-12-05 22:07:38 | Dunamale (Aththanagalu Oya) | 2.01 | 🟢 Normal | 0.000 |  |
| 2026-12-05 22:07:01 | Nagalagam Street (Kelani Ganga) | 0.70 | 🟢 Normal | 0.089 | 🔺 Rising |
| 2026-12-05 22:06:42 | Putupaula (Kalu Ganga) | 1.22 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-05 22:06:32 | Hanwella (Kelani Ganga) | 1.67 | 🟢 Normal | -0.009 |  |
| 2026-12-05 22:05:58 | Urawa (Nilwala Ganga) | 1.40 | 🟢 Normal | -0.107 |  |
| 2026-12-05 22:05:39 | Rathnapura (Kalu Ganga) | 1.51 | 🟢 Normal | 0.000 |  |
| 2026-12-05 22:05:21 | Thaldena (Mahaweli Ganga) | 1.30 | 🟢 Normal | -0.019 |  |
| 2026-12-05 22:05:00 | Badalgama (Maha Oya) | 2.85 | 🟢 Normal | 0.058 | 🔺 Rising |
| 2026-12-05 22:04:54 | Peradeniya (Mahaweli Ganga) | 3.05 | 🟢 Normal | 0.091 | 🔺 Rising |
| 2026-12-05 22:04:05 | Deraniyagala (Kelani Ganga) | 0.57 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-05 22:03:49 | Wellawaya (Kirindi Oya) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-05 22:03:42 | Baddegama (Gin Ganga) | 2.40 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-05 22:03:38 | Holombuwa (Kelani Ganga) | 0.80 | 🟢 Normal | 0.000 |  |
| 2026-12-05 22:03:31 | Thawalama (Gin Ganga) | 2.27 | 🟢 Normal | 0.052 | 🔺 Rising |
| 2026-12-05 22:03:26 | Thalgahagoda (Nilwala Ganga) | 1.51 | 🟡 Alert | 0.000 |  |
| 2026-12-05 22:03:22 | Glencourse (Kelani Ganga) | 9.95 | 🟢 Normal | 0.000 |  |
| 2026-12-05 22:03:21 | Moraketiya (Walawe Ganga) | 1.73 | 🟢 Normal | -0.010 |  |
| 2026-12-05 22:03:16 | Panadugama (Nilwala Ganga) | 5.13 | 🟡 Alert | 0.010 | 🔺 Rising |
| 2026-12-05 22:03:13 | Padiyathalawa (Maduru Oya) | 4.00 | 🟡 Alert | 0.000 |  |
| 2026-12-05 22:02:42 | Nakkala (Kumbukkan Oya) | 1.95 | 🟢 Normal | 0.256 | 🔺 Rising |
| 2026-12-05 22:02:29 | Norwood (Kelani Ganga) | 0.84 | 🟢 Normal | 0.000 |  |
| 2026-12-05 22:02:16 | Giriulla (Maha Oya) | 1.84 | 🟢 Normal | -0.010 |  |
| 2026-12-05 22:02:15 | Pitabeddara (Nilwala Ganga) | 1.95 | 🟢 Normal | -0.033 |  |
| 2026-12-05 22:02:13 | Katharagama (Menik Ganga) | -0.04 | 🟢 Normal | 0.000 |  |
| 2026-12-05 22:01:58 | Siyambalanduwa (Heda Oya) | 1.04 | 🟢 Normal | -0.010 |  |
| 2026-12-05 22:01:38 | Yaka Wewa (Ma Oya) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-05 22:01:31 | Manampitiya (Mahaweli Ganga) | 3.23 | 🟡 Alert | 0.070 | 🔺 Rising |
| 2026-12-05 22:01:31 | Kuda Oya (Kirindi Oya) | 1.54 | 🟢 Normal | 0.000 |  |
| 2026-12-05 22:01:09 | Thanamalwila (Kirindi Oya) | 1.12 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-05 22:01:31 | Manampitiya (Mahaweli Ganga) | 3.23 | 🟡 Alert | 0.070 | 🔺 Rising |
| 2026-12-05 22:03:16 | Panadugama (Nilwala Ganga) | 5.13 | 🟡 Alert | 0.010 | 🔺 Rising |
| 2026-12-05 22:03:13 | Padiyathalawa (Maduru Oya) | 4.00 | 🟡 Alert | 0.000 |  |
| 2026-12-05 22:03:26 | Thalgahagoda (Nilwala Ganga) | 1.51 | 🟡 Alert | 0.000 |  |
| 2026-12-05 18:04:04 | Weraganthota (Mahaweli Ganga) | -0.45 | 🟢 Normal | 1.410 | 🔺 Rising |
| 2026-12-05 22:02:42 | Nakkala (Kumbukkan Oya) | 1.95 | 🟢 Normal | 0.256 | 🔺 Rising |
| 2026-12-05 22:04:54 | Peradeniya (Mahaweli Ganga) | 3.05 | 🟢 Normal | 0.091 | 🔺 Rising |
| 2026-12-05 22:07:01 | Nagalagam Street (Kelani Ganga) | 0.70 | 🟢 Normal | 0.089 | 🔺 Rising |
| 2026-12-05 22:17:23 | Horowpothana (Yan Oya) | 3.92 | 🟢 Normal | 0.085 | 🔺 Rising |
| 2026-12-05 22:05:00 | Badalgama (Maha Oya) | 2.85 | 🟢 Normal | 0.058 | 🔺 Rising |
| 2026-12-05 22:03:31 | Thawalama (Gin Ganga) | 2.27 | 🟢 Normal | 0.052 | 🔺 Rising |
| 2026-12-05 22:04:05 | Deraniyagala (Kelani Ganga) | 0.57 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-05 22:33:16 | Moragaswewa (Deduru Oya) | 2.70 | 🟢 Normal | 0.027 | 🔺 Rising |
| 2026-12-05 22:06:42 | Putupaula (Kalu Ganga) | 1.22 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-05 22:18:35 | Nawalapitiya (Mahaweli Ganga) | 1.15 | 🟢 Normal | 0.016 | 🔺 Rising |
| 2026-12-05 22:03:42 | Baddegama (Gin Ganga) | 2.40 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-05 22:09:34 | Kithulgala (Kelani Ganga) | 1.67 | 🟢 Normal | 0.000 |  |
| 2026-12-05 22:03:49 | Wellawaya (Kirindi Oya) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-05 22:01:38 | Yaka Wewa (Ma Oya) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-05 18:09:42 | Galgamuwa (Mee Oya) | 0.51 | 🟢 Normal | 0.000 |  |
| 2026-12-05 22:02:29 | Norwood (Kelani Ganga) | 0.84 | 🟢 Normal | 0.000 |  |
| 2026-12-05 22:03:22 | Glencourse (Kelani Ganga) | 9.95 | 🟢 Normal | 0.000 |  |
| 2026-12-05 22:07:38 | Dunamale (Aththanagalu Oya) | 2.01 | 🟢 Normal | 0.000 |  |
| 2026-12-05 22:02:13 | Katharagama (Menik Ganga) | -0.04 | 🟢 Normal | 0.000 |  |
| 2026-12-05 22:03:38 | Holombuwa (Kelani Ganga) | 0.80 | 🟢 Normal | 0.000 |  |
| 2026-12-05 22:05:39 | Rathnapura (Kalu Ganga) | 1.51 | 🟢 Normal | 0.000 |  |
| 2026-12-05 18:05:19 | Thanthirimale (Malwathu Oya) | 1.73 | 🟢 Normal | 0.000 |  |
| 2026-12-05 22:01:31 | Kuda Oya (Kirindi Oya) | 1.54 | 🟢 Normal | 0.000 |  |
| 2026-12-05 22:01:09 | Thanamalwila (Kirindi Oya) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-05 22:06:32 | Hanwella (Kelani Ganga) | 1.67 | 🟢 Normal | -0.009 |  |
| 2026-12-05 22:03:21 | Moraketiya (Walawe Ganga) | 1.73 | 🟢 Normal | -0.010 |  |
| 2026-12-05 22:01:58 | Siyambalanduwa (Heda Oya) | 1.04 | 🟢 Normal | -0.010 |  |
| 2026-12-05 22:02:16 | Giriulla (Maha Oya) | 1.84 | 🟢 Normal | -0.010 |  |
| 2026-12-05 22:05:21 | Thaldena (Mahaweli Ganga) | 1.30 | 🟢 Normal | -0.019 |  |
| 2026-12-05 22:15:27 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.74 | 🟢 Normal | -0.025 |  |
| 2026-12-05 22:02:15 | Pitabeddara (Nilwala Ganga) | 1.95 | 🟢 Normal | -0.033 |  |
| 2026-12-05 22:10:21 | Ellagawa (Kalu Ganga) | 5.04 | 🟢 Normal | -0.041 |  |
| 2026-12-05 22:09:07 | Magura (Kalu Ganga) | 2.35 | 🟢 Normal | -0.048 |  |
| 2026-12-05 22:05:58 | Urawa (Nilwala Ganga) | 1.40 | 🟢 Normal | -0.107 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)