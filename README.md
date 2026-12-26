# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--26_14:27:24-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **353,123 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Manampitiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **41** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-26 14:27:24 | Baddegama (Gin Ganga) | 2.05 | 🟢 Normal | -0.043 |  |
| 2026-12-26 14:17:41 | Rathnapura (Kalu Ganga) | 1.45 | 🟢 Normal | 0.000 |  |
| 2026-12-26 14:15:12 | Pitabeddara (Nilwala Ganga) | 1.16 | 🟢 Normal | 0.000 |  |
| 2026-12-26 14:13:47 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.38 | 🟢 Normal | -0.018 |  |
| 2026-12-26 14:13:05 | Nagalagam Street (Kelani Ganga) | 0.46 | 🟢 Normal | 0.109 | 🔺 Rising |
| 2026-12-26 14:09:55 | Urawa (Nilwala Ganga) | 0.80 | 🟢 Normal | -0.037 |  |
| 2026-12-26 14:08:59 | Thawalama (Gin Ganga) | 1.75 | 🟢 Normal | -0.010 |  |
| 2026-12-26 14:08:25 | Peradeniya (Mahaweli Ganga) | 1.90 | 🟢 Normal | 0.000 |  |
| 2026-12-26 14:07:33 | Padiyathalawa (Maduru Oya) | 1.40 | 🟢 Normal | -0.094 |  |
| 2026-12-26 14:07:12 | Dunamale (Aththanagalu Oya) | 0.88 | 🟢 Normal | -0.010 |  |
| 2026-12-26 14:06:16 | Galgamuwa (Mee Oya) | 0.25 | 🟢 Normal | -0.009 |  |
| 2026-12-26 14:06:01 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-26 14:05:35 | Badalgama (Maha Oya) | 2.45 | 🟢 Normal | 0.000 |  |
| 2026-12-26 14:05:35 | Kithulgala (Kelani Ganga) | 1.42 | 🟢 Normal | -0.009 |  |
| 2026-12-26 14:05:06 | Manampitiya (Mahaweli Ganga) | 3.71 | 🟡 Alert | -0.099 |  |
| 2026-12-26 14:05:01 | Rathnapura (Kalu Ganga) | 1.45 | 🟢 Normal | 0.000 |  |
| 2026-12-26 14:04:56 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-26 14:04:21 | Thalgahagoda (Nilwala Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-26 14:04:18 | Panadugama (Nilwala Ganga) | 4.34 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-26 14:03:50 | Wellawaya (Kirindi Oya) | 1.28 | 🟢 Normal | 0.000 |  |
| 2026-12-26 14:03:46 | Holombuwa (Kelani Ganga) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-12-26 14:03:32 | Giriulla (Maha Oya) | 1.26 | 🟢 Normal | -0.010 |  |
| 2026-12-26 14:03:29 | Siyambalanduwa (Heda Oya) | 1.96 | 🟢 Normal | -0.118 |  |
| 2026-12-26 14:03:25 | Horowpothana (Yan Oya) | 2.21 | 🟢 Normal | 0.000 |  |
| 2026-12-26 14:03:24 | Norwood (Kelani Ganga) | 0.68 | 🟢 Normal | 0.000 |  |
| 2026-12-26 14:03:11 | Katharagama (Menik Ganga) | 0.30 | 🟢 Normal | -0.010 |  |
| 2026-12-26 14:02:59 | Hanwella (Kelani Ganga) | 0.87 | 🟢 Normal | -0.010 |  |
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

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-26 14:05:06 | Manampitiya (Mahaweli Ganga) | 3.71 | 🟡 Alert | -0.099 |  |
| 2026-12-26 14:02:14 | Putupaula (Kalu Ganga) | 0.52 | 🟢 Normal | 0.117 | 🔺 Rising |
| 2026-12-26 14:13:05 | Nagalagam Street (Kelani Ganga) | 0.46 | 🟢 Normal | 0.109 | 🔺 Rising |
| 2026-12-26 14:01:53 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-26 14:00:56 | Thanthirimale (Malwathu Oya) | 1.17 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-26 14:04:18 | Panadugama (Nilwala Ganga) | 4.34 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-26 14:00:48 | Weraganthota (Mahaweli Ganga) | -0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-26 14:03:50 | Wellawaya (Kirindi Oya) | 1.28 | 🟢 Normal | 0.000 |  |
| 2026-12-26 14:02:34 | Moragaswewa (Deduru Oya) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-26 14:01:24 | Nawalapitiya (Mahaweli Ganga) | 1.04 | 🟢 Normal | 0.000 |  |
| 2026-12-26 14:03:25 | Horowpothana (Yan Oya) | 2.21 | 🟢 Normal | 0.000 |  |
| 2026-12-26 14:15:12 | Pitabeddara (Nilwala Ganga) | 1.16 | 🟢 Normal | 0.000 |  |
| 2026-12-26 14:03:24 | Norwood (Kelani Ganga) | 0.68 | 🟢 Normal | 0.000 |  |
| 2026-12-26 14:02:33 | Deraniyagala (Kelani Ganga) | 0.41 | 🟢 Normal | 0.000 |  |
| 2026-12-26 14:06:01 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-26 14:05:35 | Badalgama (Maha Oya) | 2.45 | 🟢 Normal | 0.000 |  |
| 2026-12-26 14:03:46 | Holombuwa (Kelani Ganga) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-12-26 14:17:41 | Rathnapura (Kalu Ganga) | 1.45 | 🟢 Normal | 0.000 |  |
| 2026-12-26 14:08:25 | Peradeniya (Mahaweli Ganga) | 1.90 | 🟢 Normal | 0.000 |  |
| 2026-12-26 14:04:21 | Thalgahagoda (Nilwala Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-26 14:02:13 | Kuda Oya (Kirindi Oya) | 1.43 | 🟢 Normal | 0.000 |  |
| 2026-12-26 14:01:08 | Thanamalwila (Kirindi Oya) | 1.39 | 🟢 Normal | 0.000 |  |
| 2026-12-26 14:06:16 | Galgamuwa (Mee Oya) | 0.25 | 🟢 Normal | -0.009 |  |
| 2026-12-26 14:05:35 | Kithulgala (Kelani Ganga) | 1.42 | 🟢 Normal | -0.009 |  |
| 2026-12-26 14:08:59 | Thawalama (Gin Ganga) | 1.75 | 🟢 Normal | -0.010 |  |
| 2026-12-26 14:03:32 | Giriulla (Maha Oya) | 1.26 | 🟢 Normal | -0.010 |  |
| 2026-12-26 14:03:11 | Katharagama (Menik Ganga) | 0.30 | 🟢 Normal | -0.010 |  |
| 2026-12-26 14:07:12 | Dunamale (Aththanagalu Oya) | 0.88 | 🟢 Normal | -0.010 |  |
| 2026-12-26 14:02:59 | Hanwella (Kelani Ganga) | 0.87 | 🟢 Normal | -0.010 |  |
| 2026-12-26 14:02:44 | Thaldena (Mahaweli Ganga) | 1.03 | 🟢 Normal | -0.011 |  |
| 2026-12-26 14:13:47 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.38 | 🟢 Normal | -0.018 |  |
| 2026-12-26 14:09:55 | Urawa (Nilwala Ganga) | 0.80 | 🟢 Normal | -0.037 |  |
| 2026-12-26 14:01:53 | Nakkala (Kumbukkan Oya) | 1.60 | 🟢 Normal | -0.039 |  |
| 2026-12-26 14:01:01 | Ellagawa (Kalu Ganga) | 5.16 | 🟢 Normal | -0.040 |  |
| 2026-12-26 14:27:24 | Baddegama (Gin Ganga) | 2.05 | 🟢 Normal | -0.043 |  |
| 2026-12-26 14:00:12 | Magura (Kalu Ganga) | 2.02 | 🟢 Normal | -0.053 |  |
| 2026-12-26 14:02:33 | Glencourse (Kelani Ganga) | 9.00 | 🟢 Normal | -0.079 |  |
| 2026-12-26 14:07:33 | Padiyathalawa (Maduru Oya) | 1.40 | 🟢 Normal | -0.094 |  |
| 2026-12-26 14:03:29 | Siyambalanduwa (Heda Oya) | 1.96 | 🟢 Normal | -0.118 |  |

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

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)