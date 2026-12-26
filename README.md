# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--26_14:02:44-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **353,096 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Manampitiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **16** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-26 14:02:44 | Thaldena (Mahaweli Ganga) | 1.03 | 🟢 Normal | -0.011 |  |
| 2026-12-26 14:02:34 | Moragaswewa (Deduru Oya) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-26 14:02:33 | Deraniyagala (Kelani Ganga) | 0.41 | 🟢 Normal | 0.000 |  |
| 2026-12-26 14:02:33 | Glencourse (Kelani Ganga) | 9.00 | 🟢 Normal | -0.079 |  |
| 2026-12-26 14:02:14 | Putupaula (Kalu Ganga) | 0.52 | 🟢 Normal | 0.117 | 🔺 Rising |
| 2026-12-26 14:02:13 | Kuda Oya (Kirindi Oya) | 1.43 | 🟢 Normal | 0.000 |  |
| 2026-12-26 14:01:53 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-26 14:01:53 | Nakkala (Kumbukkan Oya) | 1.60 | 🟢 Normal | -0.039 |  |
| 2026-12-26 14:01:24 | Nawalapitiya (Mahaweli Ganga) | 1.04 | 🟢 Normal | 0.000 |  |
| 2026-12-26 14:01:08 | Thanamalwila (Kirindi Oya) | 1.39 | 🟢 Normal | 0.000 |  |
| 2026-12-26 14:01:01 | Ellagawa (Kalu Ganga) | 5.16 | 🟢 Normal | -0.040 |  |
| 2026-12-26 14:00:56 | Thanthirimale (Malwathu Oya) | 1.17 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-26 14:00:48 | Weraganthota (Mahaweli Ganga) | -0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-26 14:00:12 | Magura (Kalu Ganga) | 2.02 | 🟢 Normal | -0.053 |  |
| 2026-12-26 13:37:12 | Urawa (Nilwala Ganga) | 0.82 | 🟢 Normal | 0.000 |  |
| 2026-12-26 13:36:52 | Urawa (Nilwala Ganga) | 0.82 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-26 13:04:31 | Manampitiya (Mahaweli Ganga) | 3.81 | 🟡 Alert | -0.068 |  |
| 2026-12-26 14:02:14 | Putupaula (Kalu Ganga) | 0.52 | 🟢 Normal | 0.117 | 🔺 Rising |
| 2026-12-26 13:06:10 | Nagalagam Street (Kelani Ganga) | 0.34 | 🟢 Normal | 0.085 | 🔺 Rising |
| 2026-12-26 14:01:53 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-26 14:00:56 | Thanthirimale (Malwathu Oya) | 1.17 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-26 14:00:48 | Weraganthota (Mahaweli Ganga) | -0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-26 13:01:51 | Wellawaya (Kirindi Oya) | 1.28 | 🟢 Normal | 0.000 |  |
| 2026-12-26 14:02:34 | Moragaswewa (Deduru Oya) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-26 14:01:24 | Nawalapitiya (Mahaweli Ganga) | 1.04 | 🟢 Normal | 0.000 |  |
| 2026-12-26 13:03:47 | Giriulla (Maha Oya) | 1.27 | 🟢 Normal | 0.000 |  |
| 2026-12-26 13:00:22 | Galgamuwa (Mee Oya) | 0.26 | 🟢 Normal | 0.000 |  |
| 2026-12-26 13:03:55 | Norwood (Kelani Ganga) | 0.68 | 🟢 Normal | 0.000 |  |
| 2026-12-26 14:02:33 | Deraniyagala (Kelani Ganga) | 0.41 | 🟢 Normal | 0.000 |  |
| 2026-12-26 13:02:42 | Panadugama (Nilwala Ganga) | 4.33 | 🟢 Normal | 0.000 |  |
| 2026-12-26 13:03:36 | Padiyathalawa (Maduru Oya) | 1.50 | 🟢 Normal | 0.000 |  |
| 2026-12-26 13:08:05 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-26 13:08:57 | Dunamale (Aththanagalu Oya) | 0.89 | 🟢 Normal | 0.000 |  |
| 2026-12-26 13:03:32 | Katharagama (Menik Ganga) | 0.31 | 🟢 Normal | 0.000 |  |
| 2026-12-26 13:05:53 | Thawalama (Gin Ganga) | 1.76 | 🟢 Normal | 0.000 |  |
| 2026-12-26 13:37:12 | Urawa (Nilwala Ganga) | 0.82 | 🟢 Normal | 0.000 |  |
| 2026-12-26 14:02:13 | Kuda Oya (Kirindi Oya) | 1.43 | 🟢 Normal | 0.000 |  |
| 2026-12-26 14:01:08 | Thanamalwila (Kirindi Oya) | 1.39 | 🟢 Normal | 0.000 |  |
| 2026-12-26 13:07:03 | Horowpothana (Yan Oya) | 2.21 | 🟢 Normal | -0.009 |  |
| 2026-12-26 13:07:55 | Badalgama (Maha Oya) | 2.45 | 🟢 Normal | -0.009 |  |
| 2026-12-26 13:05:42 | Hanwella (Kelani Ganga) | 0.88 | 🟢 Normal | -0.010 |  |
| 2026-12-26 13:03:40 | Pitabeddara (Nilwala Ganga) | 1.16 | 🟢 Normal | -0.010 |  |
| 2026-12-26 13:04:56 | Holombuwa (Kelani Ganga) | 0.50 | 🟢 Normal | -0.010 |  |
| 2026-12-26 14:02:44 | Thaldena (Mahaweli Ganga) | 1.03 | 🟢 Normal | -0.011 |  |
| 2026-12-26 13:01:55 | Thalgahagoda (Nilwala Ganga) | 1.00 | 🟢 Normal | -0.013 |  |
| 2026-12-26 13:07:40 | Peradeniya (Mahaweli Ganga) | 1.90 | 🟢 Normal | -0.018 |  |
| 2026-12-26 13:02:15 | Kithulgala (Kelani Ganga) | 1.43 | 🟢 Normal | -0.020 |  |
| 2026-12-26 13:17:59 | Baddegama (Gin Ganga) | 2.10 | 🟢 Normal | -0.032 |  |
| 2026-12-26 14:01:53 | Nakkala (Kumbukkan Oya) | 1.60 | 🟢 Normal | -0.039 |  |
| 2026-12-26 13:07:17 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.40 | 🟢 Normal | -0.039 |  |
| 2026-12-26 14:01:01 | Ellagawa (Kalu Ganga) | 5.16 | 🟢 Normal | -0.040 |  |
| 2026-12-26 14:00:12 | Magura (Kalu Ganga) | 2.02 | 🟢 Normal | -0.053 |  |
| 2026-12-26 13:01:39 | Rathnapura (Kalu Ganga) | 1.44 | 🟢 Normal | -0.069 |  |
| 2026-12-26 14:02:33 | Glencourse (Kelani Ganga) | 9.00 | 🟢 Normal | -0.079 |  |
| 2026-12-26 13:02:29 | Siyambalanduwa (Heda Oya) | 2.08 | 🟢 Normal | -0.094 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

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

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)