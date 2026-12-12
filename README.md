# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--13_03:27:05-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **341,035 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Manampitiya — Alert; 🟡 Thanthirimale — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **36** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-13 03:27:05 | Panadugama (Nilwala Ganga) | 3.45 | 🟢 Normal | 0.000 |  |
| 2026-12-13 03:24:23 | Urawa (Nilwala Ganga) | 0.75 | 🟢 Normal | 0.000 |  |
| 2026-12-13 03:21:57 | Thalgahagoda (Nilwala Ganga) | 0.70 | 🟢 Normal | 0.016 | 🔺 Rising |
| 2026-12-13 03:11:31 | Magura (Kalu Ganga) | 2.55 | 🟢 Normal | -684.000 |  |
| 2026-12-13 03:11:30 | Magura (Kalu Ganga) | 2.74 | 🟢 Normal | -684.000 |  |
| 2026-12-13 03:11:29 | Magura (Kalu Ganga) | 2.91 | 🟢 Normal | -684.000 |  |
| 2026-12-13 03:09:29 | Holombuwa (Kelani Ganga) | 0.76 | 🟢 Normal | 0.000 |  |
| 2026-12-13 03:09:25 | Badalgama (Maha Oya) | 2.89 | 🟢 Normal | 0.000 |  |
| 2026-12-13 03:08:24 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-13 03:08:16 | Nagalagam Street (Kelani Ganga) | 0.76 | 🟢 Normal | 0.164 | 🔺 Rising |
| 2026-12-13 03:08:07 | Glencourse (Kelani Ganga) | 10.91 | 🟢 Normal | -0.116 |  |
| 2026-12-13 03:07:15 | Nawalapitiya (Mahaweli Ganga) | 1.41 | 🟢 Normal | 0.000 |  |
| 2026-12-13 03:07:05 | Hanwella (Kelani Ganga) | 2.68 | 🟢 Normal | 0.049 | 🔺 Rising |
| 2026-12-13 03:07:01 | Norwood (Kelani Ganga) | 1.05 | 🟢 Normal | -0.019 |  |
| 2026-12-13 03:06:52 | Nawalapitiya (Mahaweli Ganga) | 1.41 | 🟢 Normal | 0.000 |  |
| 2026-12-13 03:06:31 | Manampitiya (Mahaweli Ganga) | 3.81 | 🟡 Alert | 0.202 | 🔺 Rising |
| 2026-12-13 03:04:58 | Rathnapura (Kalu Ganga) | 2.35 | 🟢 Normal | -0.111 |  |
| 2026-12-13 03:04:57 | Katharagama (Menik Ganga) | 0.26 | 🟢 Normal | -0.105 |  |
| 2026-12-13 03:04:47 | Peradeniya (Mahaweli Ganga) | 3.65 | 🟢 Normal | 0.094 | 🔺 Rising |
| 2026-12-13 03:04:45 | Deraniyagala (Kelani Ganga) | 0.77 | 🟢 Normal | -0.030 |  |
| 2026-12-13 03:04:36 | Siyambalanduwa (Heda Oya) | 1.72 | 🟢 Normal | -0.022 |  |
| 2026-12-13 03:03:33 | Giriulla (Maha Oya) | 1.74 | 🟢 Normal | 0.032 | 🔺 Rising |
| 2026-12-13 03:03:00 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-13 03:02:46 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.46 | 🟢 Normal | 8.471 | 🔺 Rising |
| 2026-12-13 03:02:26 | Nakkala (Kumbukkan Oya) | 1.98 | 🟢 Normal | -0.071 |  |
| 2026-12-13 03:02:22 | Thanamalwila (Kirindi Oya) | 1.13 | 🟢 Normal | -0.040 |  |
| 2026-12-13 03:02:16 | Kuda Oya (Kirindi Oya) | 1.56 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-13 03:02:12 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.38 | 🟢 Normal | 8.471 | 🔺 Rising |
| 2026-12-13 03:01:54 | Kithulgala (Kelani Ganga) | 1.84 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-13 03:01:50 | Pitabeddara (Nilwala Ganga) | 1.04 | 🟢 Normal | -0.011 |  |
| 2026-12-13 03:01:46 | Dunamale (Aththanagalu Oya) | 1.32 | 🟢 Normal | 0.000 |  |
| 2026-12-13 03:01:43 | Horowpothana (Yan Oya) | 2.35 | 🟢 Normal | -0.010 |  |
| 2026-12-13 03:01:35 | Thaldena (Mahaweli Ganga) | 1.28 | 🟢 Normal | -0.082 |  |
| 2026-12-13 03:01:04 | Wellawaya (Kirindi Oya) | 1.21 | 🟢 Normal | 0.000 |  |
| 2026-12-13 03:01:01 | Thawalama (Gin Ganga) | 1.71 | 🟢 Normal | 0.000 |  |
| 2026-12-13 03:00:43 | Padiyathalawa (Maduru Oya) | 1.65 | 🟢 Normal | -0.102 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-13 03:06:31 | Manampitiya (Mahaweli Ganga) | 3.81 | 🟡 Alert | 0.202 | 🔺 Rising |
| 2026-12-12 18:00:44 | Thanthirimale (Malwathu Oya) | 6.00 | 🟡 Alert | -0.071 |  |
| 2026-12-13 03:02:46 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.46 | 🟢 Normal | 8.471 | 🔺 Rising |
| 2026-12-13 03:08:16 | Nagalagam Street (Kelani Ganga) | 0.76 | 🟢 Normal | 0.164 | 🔺 Rising |
| 2026-12-13 02:03:18 | Ellagawa (Kalu Ganga) | 5.91 | 🟢 Normal | 0.115 | 🔺 Rising |
| 2026-12-13 03:04:47 | Peradeniya (Mahaweli Ganga) | 3.65 | 🟢 Normal | 0.094 | 🔺 Rising |
| 2026-12-13 03:07:05 | Hanwella (Kelani Ganga) | 2.68 | 🟢 Normal | 0.049 | 🔺 Rising |
| 2026-12-13 03:03:33 | Giriulla (Maha Oya) | 1.74 | 🟢 Normal | 0.032 | 🔺 Rising |
| 2026-12-13 02:09:36 | Baddegama (Gin Ganga) | 1.34 | 🟢 Normal | 0.028 | 🔺 Rising |
| 2026-12-13 01:14:50 | Putupaula (Kalu Ganga) | 0.51 | 🟢 Normal | 0.026 | 🔺 Rising |
| 2026-12-13 03:02:16 | Kuda Oya (Kirindi Oya) | 1.56 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-13 03:21:57 | Thalgahagoda (Nilwala Ganga) | 0.70 | 🟢 Normal | 0.016 | 🔺 Rising |
| 2026-12-13 03:01:54 | Kithulgala (Kelani Ganga) | 1.84 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-12 18:06:44 | Weraganthota (Mahaweli Ganga) | -0.02 | 🟢 Normal | 0.000 |  |
| 2026-12-13 03:01:04 | Wellawaya (Kirindi Oya) | 1.21 | 🟢 Normal | 0.000 |  |
| 2026-12-13 02:03:45 | Moragaswewa (Deduru Oya) | 1.33 | 🟢 Normal | 0.000 |  |
| 2026-12-13 03:07:15 | Nawalapitiya (Mahaweli Ganga) | 1.41 | 🟢 Normal | 0.000 |  |
| 2026-12-13 03:03:00 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-12 18:02:42 | Galgamuwa (Mee Oya) | 0.35 | 🟢 Normal | 0.000 |  |
| 2026-12-13 03:27:05 | Panadugama (Nilwala Ganga) | 3.45 | 🟢 Normal | 0.000 |  |
| 2026-12-13 03:08:24 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-13 03:01:46 | Dunamale (Aththanagalu Oya) | 1.32 | 🟢 Normal | 0.000 |  |
| 2026-12-13 03:09:25 | Badalgama (Maha Oya) | 2.89 | 🟢 Normal | 0.000 |  |
| 2026-12-13 03:09:29 | Holombuwa (Kelani Ganga) | 0.76 | 🟢 Normal | 0.000 |  |
| 2026-12-13 03:01:01 | Thawalama (Gin Ganga) | 1.71 | 🟢 Normal | 0.000 |  |
| 2026-12-13 03:24:23 | Urawa (Nilwala Ganga) | 0.75 | 🟢 Normal | 0.000 |  |
| 2026-12-13 03:01:43 | Horowpothana (Yan Oya) | 2.35 | 🟢 Normal | -0.010 |  |
| 2026-12-13 03:01:50 | Pitabeddara (Nilwala Ganga) | 1.04 | 🟢 Normal | -0.011 |  |
| 2026-12-13 03:07:01 | Norwood (Kelani Ganga) | 1.05 | 🟢 Normal | -0.019 |  |
| 2026-12-13 03:04:36 | Siyambalanduwa (Heda Oya) | 1.72 | 🟢 Normal | -0.022 |  |
| 2026-12-13 03:04:45 | Deraniyagala (Kelani Ganga) | 0.77 | 🟢 Normal | -0.030 |  |
| 2026-12-13 03:02:22 | Thanamalwila (Kirindi Oya) | 1.13 | 🟢 Normal | -0.040 |  |
| 2026-12-13 03:02:26 | Nakkala (Kumbukkan Oya) | 1.98 | 🟢 Normal | -0.071 |  |
| 2026-12-13 03:01:35 | Thaldena (Mahaweli Ganga) | 1.28 | 🟢 Normal | -0.082 |  |
| 2026-12-13 03:00:43 | Padiyathalawa (Maduru Oya) | 1.65 | 🟢 Normal | -0.102 |  |
| 2026-12-13 03:04:57 | Katharagama (Menik Ganga) | 0.26 | 🟢 Normal | -0.105 |  |
| 2026-12-13 03:04:58 | Rathnapura (Kalu Ganga) | 2.35 | 🟢 Normal | -0.111 |  |
| 2026-12-13 03:08:07 | Glencourse (Kelani Ganga) | 10.91 | 🟢 Normal | -0.116 |  |
| 2026-12-13 03:11:31 | Magura (Kalu Ganga) | 2.55 | 🟢 Normal | -684.000 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)