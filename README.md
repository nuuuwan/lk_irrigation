# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--13_03:03:00-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **341,013 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Manampitiya — Alert; 🟡 Thanthirimale — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **17** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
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
| 2026-12-13 02:37:57 | Dunamale (Aththanagalu Oya) | 1.32 | 🟢 Normal | 0.000 |  |
| 2026-12-13 02:30:13 | Kuda Oya (Kirindi Oya) | 1.55 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-13 02:23:35 | Panadugama (Nilwala Ganga) | 3.45 | 🟢 Normal | -0.008 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-13 02:04:13 | Manampitiya (Mahaweli Ganga) | 3.60 | 🟡 Alert | 0.277 | 🔺 Rising |
| 2026-12-12 18:00:44 | Thanthirimale (Malwathu Oya) | 6.00 | 🟡 Alert | -0.071 |  |
| 2026-12-13 03:02:46 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.46 | 🟢 Normal | 8.471 | 🔺 Rising |
| 2026-12-13 02:12:39 | Nagalagam Street (Kelani Ganga) | 0.61 | 🟢 Normal | 0.174 | 🔺 Rising |
| 2026-12-13 00:04:53 | Magura (Kalu Ganga) | 2.79 | 🟢 Normal | 0.122 | 🔺 Rising |
| 2026-12-13 02:03:18 | Ellagawa (Kalu Ganga) | 5.91 | 🟢 Normal | 0.115 | 🔺 Rising |
| 2026-12-13 02:05:31 | Hanwella (Kelani Ganga) | 2.63 | 🟢 Normal | 0.081 | 🔺 Rising |
| 2026-12-13 02:05:00 | Thalgahagoda (Nilwala Ganga) | 0.68 | 🟢 Normal | 0.032 | 🔺 Rising |
| 2026-12-13 02:09:36 | Baddegama (Gin Ganga) | 1.34 | 🟢 Normal | 0.028 | 🔺 Rising |
| 2026-12-13 01:14:50 | Putupaula (Kalu Ganga) | 0.51 | 🟢 Normal | 0.026 | 🔺 Rising |
| 2026-12-13 03:02:16 | Kuda Oya (Kirindi Oya) | 1.56 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-13 02:06:42 | Giriulla (Maha Oya) | 1.71 | 🟢 Normal | 0.013 | 🔺 Rising |
| 2026-12-13 03:01:54 | Kithulgala (Kelani Ganga) | 1.84 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-12 18:06:44 | Weraganthota (Mahaweli Ganga) | -0.02 | 🟢 Normal | 0.000 |  |
| 2026-12-13 03:01:04 | Wellawaya (Kirindi Oya) | 1.21 | 🟢 Normal | 0.000 |  |
| 2026-12-13 02:03:45 | Moragaswewa (Deduru Oya) | 1.33 | 🟢 Normal | 0.000 |  |
| 2026-12-13 03:03:00 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-12 18:02:42 | Galgamuwa (Mee Oya) | 0.35 | 🟢 Normal | 0.000 |  |
| 2026-12-13 02:02:35 | Norwood (Kelani Ganga) | 1.07 | 🟢 Normal | 0.000 |  |
| 2026-12-13 02:05:31 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-13 03:01:46 | Dunamale (Aththanagalu Oya) | 1.32 | 🟢 Normal | 0.000 |  |
| 2026-12-13 02:19:23 | Katharagama (Menik Ganga) | 0.34 | 🟢 Normal | 0.000 |  |
| 2026-12-13 03:01:01 | Thawalama (Gin Ganga) | 1.71 | 🟢 Normal | 0.000 |  |
| 2026-12-13 02:08:29 | Urawa (Nilwala Ganga) | 0.75 | 🟢 Normal | 0.000 |  |
| 2026-12-13 02:12:43 | Holombuwa (Kelani Ganga) | 0.76 | 🟢 Normal | -0.005 |  |
| 2026-12-13 02:23:35 | Panadugama (Nilwala Ganga) | 3.45 | 🟢 Normal | -0.008 |  |
| 2026-12-13 03:01:43 | Horowpothana (Yan Oya) | 2.35 | 🟢 Normal | -0.010 |  |
| 2026-12-13 03:01:50 | Pitabeddara (Nilwala Ganga) | 1.04 | 🟢 Normal | -0.011 |  |
| 2026-12-13 02:04:00 | Badalgama (Maha Oya) | 2.89 | 🟢 Normal | -0.011 |  |
| 2026-12-13 02:08:56 | Siyambalanduwa (Heda Oya) | 1.74 | 🟢 Normal | -0.019 |  |
| 2026-12-13 02:01:09 | Peradeniya (Mahaweli Ganga) | 3.55 | 🟢 Normal | -0.031 |  |
| 2026-12-13 01:29:49 | Nawalapitiya (Mahaweli Ganga) | 1.48 | 🟢 Normal | -0.036 |  |
| 2026-12-13 02:06:04 | Glencourse (Kelani Ganga) | 11.03 | 🟢 Normal | -0.037 |  |
| 2026-12-13 03:02:22 | Thanamalwila (Kirindi Oya) | 1.13 | 🟢 Normal | -0.040 |  |
| 2026-12-13 02:05:20 | Deraniyagala (Kelani Ganga) | 0.80 | 🟢 Normal | -0.054 |  |
| 2026-12-13 03:02:26 | Nakkala (Kumbukkan Oya) | 1.98 | 🟢 Normal | -0.071 |  |
| 2026-12-13 03:01:35 | Thaldena (Mahaweli Ganga) | 1.28 | 🟢 Normal | -0.082 |  |
| 2026-12-13 03:00:43 | Padiyathalawa (Maduru Oya) | 1.65 | 🟢 Normal | -0.102 |  |
| 2026-12-13 02:05:26 | Rathnapura (Kalu Ganga) | 2.46 | 🟢 Normal | -0.108 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)