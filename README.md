# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--26_12:18:36-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **353,041 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Manampitiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **42** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-26 12:18:36 | Thawalama (Gin Ganga) | 1.76 | 🟢 Normal | -0.008 |  |
| 2026-12-26 12:16:27 | Thalgahagoda (Nilwala Ganga) | 1.01 | 🟢 Normal | -0.018 |  |
| 2026-12-26 12:06:09 | Holombuwa (Kelani Ganga) | 0.51 | 🟢 Normal | 0.000 |  |
| 2026-12-26 12:05:55 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.44 | 🟢 Normal | 163.636 | 🔺 Rising |
| 2026-12-26 12:05:33 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.44 | 🟢 Normal | 163.636 | 🔺 Rising |
| 2026-12-26 12:05:18 | Galgamuwa (Mee Oya) | 0.26 | 🟢 Normal | 0.000 |  |
| 2026-12-26 12:05:15 | Galgamuwa (Mee Oya) | 0.26 | 🟢 Normal | 0.000 |  |
| 2026-12-26 12:05:10 | Magura (Kalu Ganga) | 2.12 | 🟢 Normal | -0.057 |  |
| 2026-12-26 12:05:06 | Urawa (Nilwala Ganga) | 0.84 | 🟢 Normal | -0.026 |  |
| 2026-12-26 12:05:00 | Panadugama (Nilwala Ganga) | 4.33 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-26 12:04:58 | Hanwella (Kelani Ganga) | 0.89 | 🟢 Normal | -0.019 |  |
| 2026-12-26 12:04:58 | Siyambalanduwa (Heda Oya) | 2.17 | 🟢 Normal | -0.149 |  |
| 2026-12-26 12:03:50 | Pitabeddara (Nilwala Ganga) | 1.17 | 🟢 Normal | 0.000 |  |
| 2026-12-26 12:03:42 | Norwood (Kelani Ganga) | 0.68 | 🟢 Normal | 0.000 |  |
| 2026-12-26 12:03:41 | Giriulla (Maha Oya) | 1.27 | 🟢 Normal | -0.010 |  |
| 2026-12-26 12:03:19 | Badalgama (Maha Oya) | 2.46 | 🟢 Normal | 0.000 |  |
| 2026-12-26 12:03:13 | Katharagama (Menik Ganga) | 0.31 | 🟢 Normal | 0.000 |  |
| 2026-12-26 12:03:02 | Baddegama (Gin Ganga) | 2.14 | 🟢 Normal | -36.000 |  |
| 2026-12-26 12:03:01 | Baddegama (Gin Ganga) | 2.15 | 🟢 Normal | -36.000 |  |
| 2026-12-26 12:02:57 | Nawalapitiya (Mahaweli Ganga) | 1.04 | 🟢 Normal | 0.000 |  |
| 2026-12-26 12:02:54 | Padiyathalawa (Maduru Oya) | 1.50 | 🟢 Normal | 0.000 |  |
| 2026-12-26 12:02:53 | Wellawaya (Kirindi Oya) | 1.28 | 🟢 Normal | -0.020 |  |
| 2026-12-26 12:02:49 | Glencourse (Kelani Ganga) | 9.10 | 🟢 Normal | -0.060 |  |
| 2026-12-26 12:02:44 | Kithulgala (Kelani Ganga) | 1.45 | 🟢 Normal | -0.010 |  |
| 2026-12-26 12:02:43 | Manampitiya (Mahaweli Ganga) | 3.88 | 🟡 Alert | -0.073 |  |
| 2026-12-26 12:02:40 | Kuda Oya (Kirindi Oya) | 1.44 | 🟢 Normal | 0.000 |  |
| 2026-12-26 12:02:37 | Yaka Wewa (Ma Oya) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-26 12:02:24 | Thaldena (Mahaweli Ganga) | 1.07 | 🟢 Normal | 0.000 |  |
| 2026-12-26 12:02:21 | Thanthirimale (Malwathu Oya) | 1.16 | 🟢 Normal | 0.000 |  |
| 2026-12-26 12:02:21 | Deraniyagala (Kelani Ganga) | 0.42 | 🟢 Normal | -0.010 |  |
| 2026-12-26 12:02:08 | Nakkala (Kumbukkan Oya) | 1.66 | 🟢 Normal | -0.042 |  |
| 2026-12-26 12:02:08 | Ellagawa (Kalu Ganga) | 5.24 | 🟢 Normal | -0.030 |  |
| 2026-12-26 12:02:07 | Putupaula (Kalu Ganga) | 0.44 | 🟢 Normal | -0.066 |  |
| 2026-12-26 12:02:04 | Thanamalwila (Kirindi Oya) | 1.40 | 🟢 Normal | 0.000 |  |
| 2026-12-26 12:01:33 | Dunamale (Aththanagalu Oya) | 0.89 | 🟢 Normal | 0.000 |  |
| 2026-12-26 12:01:32 | Nagalagam Street (Kelani Ganga) | 0.24 | 🟢 Normal | 0.096 | 🔺 Rising |
| 2026-12-26 12:01:26 | Weraganthota (Mahaweli Ganga) | -0.26 | 🟢 Normal | -0.416 |  |
| 2026-12-26 12:01:15 | Peradeniya (Mahaweli Ganga) | 1.92 | 🟢 Normal | -0.068 |  |
| 2026-12-26 12:01:13 | Rathnapura (Kalu Ganga) | 1.51 | 🟢 Normal | -0.097 |  |
| 2026-12-26 12:01:07 | Horowpothana (Yan Oya) | 2.22 | 🟢 Normal | -0.010 |  |
| 2026-12-26 12:00:57 | Moragaswewa (Deduru Oya) | 1.16 | 🟢 Normal | 0.000 |  |
| 2026-12-26 12:00:43 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.021 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-26 12:02:43 | Manampitiya (Mahaweli Ganga) | 3.88 | 🟡 Alert | -0.073 |  |
| 2026-12-26 12:05:55 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.44 | 🟢 Normal | 163.636 | 🔺 Rising |
| 2026-12-26 12:01:32 | Nagalagam Street (Kelani Ganga) | 0.24 | 🟢 Normal | 0.096 | 🔺 Rising |
| 2026-12-26 12:00:43 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-26 12:05:00 | Panadugama (Nilwala Ganga) | 4.33 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-26 12:00:57 | Moragaswewa (Deduru Oya) | 1.16 | 🟢 Normal | 0.000 |  |
| 2026-12-26 12:02:57 | Nawalapitiya (Mahaweli Ganga) | 1.04 | 🟢 Normal | 0.000 |  |
| 2026-12-26 12:02:37 | Yaka Wewa (Ma Oya) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-26 12:05:18 | Galgamuwa (Mee Oya) | 0.26 | 🟢 Normal | 0.000 |  |
| 2026-12-26 12:03:50 | Pitabeddara (Nilwala Ganga) | 1.17 | 🟢 Normal | 0.000 |  |
| 2026-12-26 12:03:42 | Norwood (Kelani Ganga) | 0.68 | 🟢 Normal | 0.000 |  |
| 2026-12-26 12:02:54 | Padiyathalawa (Maduru Oya) | 1.50 | 🟢 Normal | 0.000 |  |
| 2026-12-26 12:01:33 | Dunamale (Aththanagalu Oya) | 0.89 | 🟢 Normal | 0.000 |  |
| 2026-12-26 12:02:24 | Thaldena (Mahaweli Ganga) | 1.07 | 🟢 Normal | 0.000 |  |
| 2026-12-26 12:03:13 | Katharagama (Menik Ganga) | 0.31 | 🟢 Normal | 0.000 |  |
| 2026-12-26 12:03:19 | Badalgama (Maha Oya) | 2.46 | 🟢 Normal | 0.000 |  |
| 2026-12-26 12:06:09 | Holombuwa (Kelani Ganga) | 0.51 | 🟢 Normal | 0.000 |  |
| 2026-12-26 12:02:21 | Thanthirimale (Malwathu Oya) | 1.16 | 🟢 Normal | 0.000 |  |
| 2026-12-26 12:02:40 | Kuda Oya (Kirindi Oya) | 1.44 | 🟢 Normal | 0.000 |  |
| 2026-12-26 12:02:04 | Thanamalwila (Kirindi Oya) | 1.40 | 🟢 Normal | 0.000 |  |
| 2026-12-26 12:18:36 | Thawalama (Gin Ganga) | 1.76 | 🟢 Normal | -0.008 |  |
| 2026-12-26 12:03:41 | Giriulla (Maha Oya) | 1.27 | 🟢 Normal | -0.010 |  |
| 2026-12-26 12:02:21 | Deraniyagala (Kelani Ganga) | 0.42 | 🟢 Normal | -0.010 |  |
| 2026-12-26 12:01:07 | Horowpothana (Yan Oya) | 2.22 | 🟢 Normal | -0.010 |  |
| 2026-12-26 12:02:44 | Kithulgala (Kelani Ganga) | 1.45 | 🟢 Normal | -0.010 |  |
| 2026-12-26 12:16:27 | Thalgahagoda (Nilwala Ganga) | 1.01 | 🟢 Normal | -0.018 |  |
| 2026-12-26 12:04:58 | Hanwella (Kelani Ganga) | 0.89 | 🟢 Normal | -0.019 |  |
| 2026-12-26 12:02:53 | Wellawaya (Kirindi Oya) | 1.28 | 🟢 Normal | -0.020 |  |
| 2026-12-26 12:05:06 | Urawa (Nilwala Ganga) | 0.84 | 🟢 Normal | -0.026 |  |
| 2026-12-26 12:02:08 | Ellagawa (Kalu Ganga) | 5.24 | 🟢 Normal | -0.030 |  |
| 2026-12-26 12:02:08 | Nakkala (Kumbukkan Oya) | 1.66 | 🟢 Normal | -0.042 |  |
| 2026-12-26 12:05:10 | Magura (Kalu Ganga) | 2.12 | 🟢 Normal | -0.057 |  |
| 2026-12-26 12:02:49 | Glencourse (Kelani Ganga) | 9.10 | 🟢 Normal | -0.060 |  |
| 2026-12-26 12:02:07 | Putupaula (Kalu Ganga) | 0.44 | 🟢 Normal | -0.066 |  |
| 2026-12-26 12:01:15 | Peradeniya (Mahaweli Ganga) | 1.92 | 🟢 Normal | -0.068 |  |
| 2026-12-26 12:01:13 | Rathnapura (Kalu Ganga) | 1.51 | 🟢 Normal | -0.097 |  |
| 2026-12-26 12:04:58 | Siyambalanduwa (Heda Oya) | 2.17 | 🟢 Normal | -0.149 |  |
| 2026-12-26 12:01:26 | Weraganthota (Mahaweli Ganga) | -0.26 | 🟢 Normal | -0.416 |  |
| 2026-12-26 12:03:02 | Baddegama (Gin Ganga) | 2.14 | 🟢 Normal | -36.000 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)