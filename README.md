# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--18_00:14:20-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **345,429 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **38** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-18 00:14:20 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.16 | 🟢 Normal | -0.017 |  |
| 2026-12-18 00:13:54 | Rathnapura (Kalu Ganga) | 1.44 | 🟢 Normal | 0.000 |  |
| 2026-12-18 00:10:07 | Katharagama (Menik Ganga) | 0.43 | 🟢 Normal | 0.000 |  |
| 2026-12-18 00:09:48 | Nawalapitiya (Mahaweli Ganga) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-18 00:08:51 | Norwood (Kelani Ganga) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-18 00:08:28 | Norwood (Kelani Ganga) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-18 00:07:51 | Badalgama (Maha Oya) | 2.75 | 🟢 Normal | -0.019 |  |
| 2026-12-18 00:07:15 | Nakkala (Kumbukkan Oya) | 1.22 | 🟢 Normal | 0.000 |  |
| 2026-12-18 00:05:59 | Panadugama (Nilwala Ganga) | 3.21 | 🟢 Normal | 0.000 |  |
| 2026-12-18 00:05:54 | Manampitiya (Mahaweli Ganga) | 2.24 | 🟢 Normal | -0.020 |  |
| 2026-12-18 00:05:29 | Baddegama (Gin Ganga) | 1.22 | 🟢 Normal | -0.022 |  |
| 2026-12-18 00:05:25 | Putupaula (Kalu Ganga) | 0.63 | 🟢 Normal | -0.030 |  |
| 2026-12-18 00:05:12 | Panadugama (Nilwala Ganga) | 3.21 | 🟢 Normal | 0.000 |  |
| 2026-12-18 00:04:55 | Padiyathalawa (Maduru Oya) | 0.96 | 🟢 Normal | 0.000 |  |
| 2026-12-18 00:04:46 | Holombuwa (Kelani Ganga) | 0.65 | 🟢 Normal | -0.005 |  |
| 2026-12-18 00:04:40 | Magura (Kalu Ganga) | 1.44 | 🟢 Normal | 0.000 |  |
| 2026-12-18 00:04:36 | Peradeniya (Mahaweli Ganga) | 2.89 | 🟢 Normal | -0.066 |  |
| 2026-12-18 00:04:36 | Kithulgala (Kelani Ganga) | 1.69 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-18 00:04:25 | Hanwella (Kelani Ganga) | 1.65 | 🟢 Normal | -0.019 |  |
| 2026-12-18 00:04:13 | Thalgahagoda (Nilwala Ganga) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-18 00:03:56 | Wellawaya (Kirindi Oya) | 1.05 | 🟢 Normal | 0.000 |  |
| 2026-12-18 00:03:49 | Urawa (Nilwala Ganga) | 0.88 | 🟢 Normal | 0.000 |  |
| 2026-12-18 00:03:05 | Thaldena (Mahaweli Ganga) | 0.75 | 🟢 Normal | 0.000 |  |
| 2026-12-18 00:03:03 | Thawalama (Gin Ganga) | 1.53 | 🟢 Normal | -0.010 |  |
| 2026-12-18 00:02:55 | Deraniyagala (Kelani Ganga) | 0.70 | 🟢 Normal | 0.050 | 🔺 Rising |
| 2026-12-18 00:02:33 | Kuda Oya (Kirindi Oya) | 1.50 | 🟢 Normal | -0.010 |  |
| 2026-12-18 00:02:28 | Thalgahagoda (Nilwala Ganga) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-18 00:02:24 | Glencourse (Kelani Ganga) | 9.87 | 🟢 Normal | -0.021 |  |
| 2026-12-18 00:02:12 | Ellagawa (Kalu Ganga) | 5.11 | 🟢 Normal | -0.010 |  |
| 2026-12-18 00:01:43 | Nagalagam Street (Kelani Ganga) | 0.43 | 🟢 Normal | -0.061 |  |
| 2026-12-18 00:01:40 | Giriulla (Maha Oya) | 1.49 | 🟢 Normal | -0.010 |  |
| 2026-12-18 00:01:29 | Dunamale (Aththanagalu Oya) | 1.70 | 🟢 Normal | -0.041 |  |
| 2026-12-18 00:01:27 | Pitabeddara (Nilwala Ganga) | 0.98 | 🟢 Normal | 0.000 |  |
| 2026-12-18 00:01:13 | Siyambalanduwa (Heda Oya) | 1.32 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-18 00:01:11 | Moragaswewa (Deduru Oya) | 1.28 | 🟢 Normal | 0.000 |  |
| 2026-12-18 00:00:37 | Moraketiya (Walawe Ganga) | 1.45 | 🟢 Normal | -0.050 |  |
| 2026-12-18 00:00:31 | Thanamalwila (Kirindi Oya) | 1.08 | 🟢 Normal | 0.000 |  |
| 2026-12-18 00:00:10 | Thanamalwila (Kirindi Oya) | 1.08 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-17 18:02:48 | Weraganthota (Mahaweli Ganga) | 0.14 | 🟢 Normal | 1.382 | 🔺 Rising |
| 2026-12-18 00:02:55 | Deraniyagala (Kelani Ganga) | 0.70 | 🟢 Normal | 0.050 | 🔺 Rising |
| 2026-12-18 00:01:13 | Siyambalanduwa (Heda Oya) | 1.32 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-18 00:04:36 | Kithulgala (Kelani Ganga) | 1.69 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-18 00:03:56 | Wellawaya (Kirindi Oya) | 1.05 | 🟢 Normal | 0.000 |  |
| 2026-12-18 00:07:15 | Nakkala (Kumbukkan Oya) | 1.22 | 🟢 Normal | 0.000 |  |
| 2026-12-18 00:01:11 | Moragaswewa (Deduru Oya) | 1.28 | 🟢 Normal | 0.000 |  |
| 2026-12-18 00:09:48 | Nawalapitiya (Mahaweli Ganga) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-17 23:02:39 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-17 23:33:15 | Horowpothana (Yan Oya) | 2.19 | 🟢 Normal | 0.000 |  |
| 2026-12-18 00:04:40 | Magura (Kalu Ganga) | 1.44 | 🟢 Normal | 0.000 |  |
| 2026-12-18 00:01:27 | Pitabeddara (Nilwala Ganga) | 0.98 | 🟢 Normal | 0.000 |  |
| 2026-12-18 00:08:51 | Norwood (Kelani Ganga) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-18 00:05:59 | Panadugama (Nilwala Ganga) | 3.21 | 🟢 Normal | 0.000 |  |
| 2026-12-18 00:04:55 | Padiyathalawa (Maduru Oya) | 0.96 | 🟢 Normal | 0.000 |  |
| 2026-12-18 00:03:05 | Thaldena (Mahaweli Ganga) | 0.75 | 🟢 Normal | 0.000 |  |
| 2026-12-18 00:10:07 | Katharagama (Menik Ganga) | 0.43 | 🟢 Normal | 0.000 |  |
| 2026-12-18 00:13:54 | Rathnapura (Kalu Ganga) | 1.44 | 🟢 Normal | 0.000 |  |
| 2026-12-17 18:01:30 | Thanthirimale (Malwathu Oya) | 2.10 | 🟢 Normal | 0.000 |  |
| 2026-12-18 00:03:49 | Urawa (Nilwala Ganga) | 0.88 | 🟢 Normal | 0.000 |  |
| 2026-12-18 00:04:13 | Thalgahagoda (Nilwala Ganga) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-18 00:00:31 | Thanamalwila (Kirindi Oya) | 1.08 | 🟢 Normal | 0.000 |  |
| 2026-12-18 00:04:46 | Holombuwa (Kelani Ganga) | 0.65 | 🟢 Normal | -0.005 |  |
| 2026-12-18 00:02:12 | Ellagawa (Kalu Ganga) | 5.11 | 🟢 Normal | -0.010 |  |
| 2026-12-18 00:02:33 | Kuda Oya (Kirindi Oya) | 1.50 | 🟢 Normal | -0.010 |  |
| 2026-12-18 00:03:03 | Thawalama (Gin Ganga) | 1.53 | 🟢 Normal | -0.010 |  |
| 2026-12-18 00:01:40 | Giriulla (Maha Oya) | 1.49 | 🟢 Normal | -0.010 |  |
| 2026-12-18 00:14:20 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.16 | 🟢 Normal | -0.017 |  |
| 2026-12-18 00:07:51 | Badalgama (Maha Oya) | 2.75 | 🟢 Normal | -0.019 |  |
| 2026-12-18 00:04:25 | Hanwella (Kelani Ganga) | 1.65 | 🟢 Normal | -0.019 |  |
| 2026-12-18 00:05:54 | Manampitiya (Mahaweli Ganga) | 2.24 | 🟢 Normal | -0.020 |  |
| 2026-12-17 18:02:45 | Galgamuwa (Mee Oya) | 0.95 | 🟢 Normal | -0.020 |  |
| 2026-12-18 00:02:24 | Glencourse (Kelani Ganga) | 9.87 | 🟢 Normal | -0.021 |  |
| 2026-12-18 00:05:29 | Baddegama (Gin Ganga) | 1.22 | 🟢 Normal | -0.022 |  |
| 2026-12-18 00:05:25 | Putupaula (Kalu Ganga) | 0.63 | 🟢 Normal | -0.030 |  |
| 2026-12-18 00:01:29 | Dunamale (Aththanagalu Oya) | 1.70 | 🟢 Normal | -0.041 |  |
| 2026-12-18 00:00:37 | Moraketiya (Walawe Ganga) | 1.45 | 🟢 Normal | -0.050 |  |
| 2026-12-18 00:01:43 | Nagalagam Street (Kelani Ganga) | 0.43 | 🟢 Normal | -0.061 |  |
| 2026-12-18 00:04:36 | Peradeniya (Mahaweli Ganga) | 2.89 | 🟢 Normal | -0.066 |  |

## River Water Level Charts by Station

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)