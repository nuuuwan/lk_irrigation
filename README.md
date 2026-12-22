# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--23_00:15:41-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **349,904 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **34** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-23 00:15:41 | Norwood (Kelani Ganga) | 0.69 | 🟢 Normal | 0.000 |  |
| 2026-12-23 00:14:16 | Glencourse (Kelani Ganga) | 9.29 | 🟢 Normal | 0.041 | 🔺 Rising |
| 2026-12-23 00:13:56 | Rathnapura (Kalu Ganga) | 1.12 | 🟢 Normal | -0.017 |  |
| 2026-12-23 00:13:39 | Thalgahagoda (Nilwala Ganga) | 0.42 | 🟢 Normal | 0.000 |  |
| 2026-12-23 00:12:45 | Ellagawa (Kalu Ganga) | 4.51 | 🟢 Normal | 0.000 |  |
| 2026-12-23 00:11:55 | Urawa (Nilwala Ganga) | 0.81 | 🟢 Normal | -0.009 |  |
| 2026-12-23 00:11:39 | Putupaula (Kalu Ganga) | 0.49 | 🟢 Normal | 0.070 | 🔺 Rising |
| 2026-12-23 00:09:45 | Wellawaya (Kirindi Oya) | 1.31 | 🟢 Normal | 0.000 |  |
| 2026-12-23 00:09:14 | Pitabeddara (Nilwala Ganga) | 1.08 | 🟢 Normal | 0.000 |  |
| 2026-12-23 00:08:10 | Thanamalwila (Kirindi Oya) | 1.29 | 🟢 Normal | 0.000 |  |
| 2026-12-23 00:07:48 | Kalawellawa (Millakanda) (Kalu Ganga) | 1.84 | 🟢 Normal | 0.041 | 🔺 Rising |
| 2026-12-23 00:06:51 | Kuda Oya (Kirindi Oya) | 1.43 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-23 00:06:17 | Katharagama (Menik Ganga) | 0.42 | 🟢 Normal | 0.000 |  |
| 2026-12-23 00:06:09 | Holombuwa (Kelani Ganga) | 0.51 | 🟢 Normal | 0.000 |  |
| 2026-12-23 00:05:57 | Kithulgala (Kelani Ganga) | 1.65 | 🟢 Normal | 0.049 | 🔺 Rising |
| 2026-12-23 00:04:32 | Deraniyagala (Kelani Ganga) | 0.45 | 🟢 Normal | -0.019 |  |
| 2026-12-23 00:04:15 | Panadugama (Nilwala Ganga) | 3.02 | 🟢 Normal | 0.000 |  |
| 2026-12-23 00:03:37 | Siyambalanduwa (Heda Oya) | 0.76 | 🟢 Normal | 0.000 |  |
| 2026-12-23 00:03:17 | Thaldena (Mahaweli Ganga) | 0.70 | 🟢 Normal | -0.011 |  |
| 2026-12-23 00:03:16 | Nagalagam Street (Kelani Ganga) | 0.52 | 🟢 Normal | 0.119 | 🔺 Rising |
| 2026-12-23 00:03:02 | Baddegama (Gin Ganga) | 1.18 | 🟢 Normal | 0.219 | 🔺 Rising |
| 2026-12-23 00:02:56 | Peradeniya (Mahaweli Ganga) | 2.03 | 🟢 Normal | -0.030 |  |
| 2026-12-23 00:02:56 | Thawalama (Gin Ganga) | 1.80 | 🟢 Normal | -0.076 |  |
| 2026-12-23 00:02:53 | Giriulla (Maha Oya) | 1.24 | 🟢 Normal | -0.011 |  |
| 2026-12-23 00:02:40 | Manampitiya (Mahaweli Ganga) | 1.97 | 🟢 Normal | -0.042 |  |
| 2026-12-23 00:02:31 | Moraketiya (Walawe Ganga) | 1.69 | 🟢 Normal | 0.000 |  |
| 2026-12-23 00:02:27 | Padiyathalawa (Maduru Oya) | 0.88 | 🟢 Normal | 0.000 |  |
| 2026-12-23 00:02:26 | Badalgama (Maha Oya) | 2.42 | 🟢 Normal | -0.010 |  |
| 2026-12-23 00:02:16 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-23 00:01:51 | Hanwella (Kelani Ganga) | 0.97 | 🟢 Normal | -0.021 |  |
| 2026-12-23 00:01:43 | Dunamale (Aththanagalu Oya) | 1.31 | 🟢 Normal | 0.000 |  |
| 2026-12-23 00:01:24 | Nawalapitiya (Mahaweli Ganga) | 1.00 | 🟢 Normal | -0.010 |  |
| 2026-12-23 00:00:53 | Nakkala (Kumbukkan Oya) | 1.09 | 🟢 Normal | -0.101 |  |
| 2026-12-23 00:00:33 | Moragaswewa (Deduru Oya) | 1.13 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-23 00:03:02 | Baddegama (Gin Ganga) | 1.18 | 🟢 Normal | 0.219 | 🔺 Rising |
| 2026-12-23 00:03:16 | Nagalagam Street (Kelani Ganga) | 0.52 | 🟢 Normal | 0.119 | 🔺 Rising |
| 2026-12-23 00:11:39 | Putupaula (Kalu Ganga) | 0.49 | 🟢 Normal | 0.070 | 🔺 Rising |
| 2026-12-23 00:05:57 | Kithulgala (Kelani Ganga) | 1.65 | 🟢 Normal | 0.049 | 🔺 Rising |
| 2026-12-23 00:14:16 | Glencourse (Kelani Ganga) | 9.29 | 🟢 Normal | 0.041 | 🔺 Rising |
| 2026-12-23 00:07:48 | Kalawellawa (Millakanda) (Kalu Ganga) | 1.84 | 🟢 Normal | 0.041 | 🔺 Rising |
| 2026-12-22 23:04:21 | Horowpothana (Yan Oya) | 2.28 | 🟢 Normal | 0.012 | 🔺 Rising |
| 2026-12-23 00:06:51 | Kuda Oya (Kirindi Oya) | 1.43 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-23 00:09:45 | Wellawaya (Kirindi Oya) | 1.31 | 🟢 Normal | 0.000 |  |
| 2026-12-23 00:00:33 | Moragaswewa (Deduru Oya) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-23 00:02:16 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-22 18:05:25 | Galgamuwa (Mee Oya) | 0.39 | 🟢 Normal | 0.000 |  |
| 2026-12-22 23:05:35 | Magura (Kalu Ganga) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-23 00:09:14 | Pitabeddara (Nilwala Ganga) | 1.08 | 🟢 Normal | 0.000 |  |
| 2026-12-23 00:15:41 | Norwood (Kelani Ganga) | 0.69 | 🟢 Normal | 0.000 |  |
| 2026-12-23 00:12:45 | Ellagawa (Kalu Ganga) | 4.51 | 🟢 Normal | 0.000 |  |
| 2026-12-23 00:04:15 | Panadugama (Nilwala Ganga) | 3.02 | 🟢 Normal | 0.000 |  |
| 2026-12-23 00:02:27 | Padiyathalawa (Maduru Oya) | 0.88 | 🟢 Normal | 0.000 |  |
| 2026-12-23 00:02:31 | Moraketiya (Walawe Ganga) | 1.69 | 🟢 Normal | 0.000 |  |
| 2026-12-23 00:03:37 | Siyambalanduwa (Heda Oya) | 0.76 | 🟢 Normal | 0.000 |  |
| 2026-12-23 00:01:43 | Dunamale (Aththanagalu Oya) | 1.31 | 🟢 Normal | 0.000 |  |
| 2026-12-23 00:06:17 | Katharagama (Menik Ganga) | 0.42 | 🟢 Normal | 0.000 |  |
| 2026-12-23 00:06:09 | Holombuwa (Kelani Ganga) | 0.51 | 🟢 Normal | 0.000 |  |
| 2026-12-22 18:03:12 | Thanthirimale (Malwathu Oya) | 1.38 | 🟢 Normal | 0.000 |  |
| 2026-12-23 00:13:39 | Thalgahagoda (Nilwala Ganga) | 0.42 | 🟢 Normal | 0.000 |  |
| 2026-12-23 00:08:10 | Thanamalwila (Kirindi Oya) | 1.29 | 🟢 Normal | 0.000 |  |
| 2026-12-23 00:11:55 | Urawa (Nilwala Ganga) | 0.81 | 🟢 Normal | -0.009 |  |
| 2026-12-23 00:01:24 | Nawalapitiya (Mahaweli Ganga) | 1.00 | 🟢 Normal | -0.010 |  |
| 2026-12-23 00:02:26 | Badalgama (Maha Oya) | 2.42 | 🟢 Normal | -0.010 |  |
| 2026-12-23 00:03:17 | Thaldena (Mahaweli Ganga) | 0.70 | 🟢 Normal | -0.011 |  |
| 2026-12-23 00:02:53 | Giriulla (Maha Oya) | 1.24 | 🟢 Normal | -0.011 |  |
| 2026-12-23 00:13:56 | Rathnapura (Kalu Ganga) | 1.12 | 🟢 Normal | -0.017 |  |
| 2026-12-23 00:04:32 | Deraniyagala (Kelani Ganga) | 0.45 | 🟢 Normal | -0.019 |  |
| 2026-12-22 18:00:17 | Weraganthota (Mahaweli Ganga) | -1.64 | 🟢 Normal | -0.020 |  |
| 2026-12-23 00:01:51 | Hanwella (Kelani Ganga) | 0.97 | 🟢 Normal | -0.021 |  |
| 2026-12-23 00:02:56 | Peradeniya (Mahaweli Ganga) | 2.03 | 🟢 Normal | -0.030 |  |
| 2026-12-23 00:02:40 | Manampitiya (Mahaweli Ganga) | 1.97 | 🟢 Normal | -0.042 |  |
| 2026-12-23 00:02:56 | Thawalama (Gin Ganga) | 1.80 | 🟢 Normal | -0.076 |  |
| 2026-12-23 00:00:53 | Nakkala (Kumbukkan Oya) | 1.09 | 🟢 Normal | -0.101 |  |

## River Water Level Charts by Station

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)