# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--22_02:27:01-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **349,064 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **30** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-22 02:27:01 | Manampitiya (Mahaweli Ganga) | 2.33 | 🟢 Normal | 0.000 |  |
| 2026-12-22 02:13:37 | Deraniyagala (Kelani Ganga) | 0.53 | 🟢 Normal | -43.200 |  |
| 2026-12-22 02:11:35 | Holombuwa (Kelani Ganga) | 0.53 | 🟢 Normal | -0.005 |  |
| 2026-12-22 02:10:39 | Wellawaya (Kirindi Oya) | 0.98 | 🟢 Normal | 0.000 |  |
| 2026-12-22 02:09:30 | Kithulgala (Kelani Ganga) | 1.69 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-22 02:06:44 | Urawa (Nilwala Ganga) | 0.85 | 🟢 Normal | 0.000 |  |
| 2026-12-22 02:06:40 | Thanamalwila (Kirindi Oya) | 1.03 | 🟢 Normal | 0.000 |  |
| 2026-12-22 02:05:46 | Baddegama (Gin Ganga) | 1.10 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-22 02:05:45 | Siyambalanduwa (Heda Oya) | 0.79 | 🟢 Normal | -0.010 |  |
| 2026-12-22 02:05:25 | Thaldena (Mahaweli Ganga) | 0.74 | 🟢 Normal | -0.010 |  |
| 2026-12-22 02:04:54 | Horowpothana (Yan Oya) | 2.11 | 🟢 Normal | -0.002 |  |
| 2026-12-22 02:04:48 | Glencourse (Kelani Ganga) | 9.56 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-22 02:04:37 | Thawalama (Gin Ganga) | 1.41 | 🟢 Normal | 0.000 |  |
| 2026-12-22 02:04:18 | Norwood (Kelani Ganga) | 0.70 | 🟢 Normal | -0.010 |  |
| 2026-12-22 02:04:09 | Thalgahagoda (Nilwala Ganga) | 0.46 | 🟢 Normal | 0.000 |  |
| 2026-12-22 02:03:44 | Giriulla (Maha Oya) | 1.27 | 🟢 Normal | -0.010 |  |
| 2026-12-22 02:03:29 | Katharagama (Menik Ganga) | 0.43 | 🟢 Normal | 0.000 |  |
| 2026-12-22 02:03:21 | Nawalapitiya (Mahaweli Ganga) | 1.04 | 🟢 Normal | 0.000 |  |
| 2026-12-22 02:02:54 | Rathnapura (Kalu Ganga) | 1.09 | 🟢 Normal | -0.017 |  |
| 2026-12-22 02:02:48 | Dunamale (Aththanagalu Oya) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-22 02:02:43 | Pitabeddara (Nilwala Ganga) | 1.00 | 🟢 Normal | -0.022 |  |
| 2026-12-22 02:02:16 | Moragaswewa (Deduru Oya) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-22 02:02:11 | Badalgama (Maha Oya) | 2.48 | 🟢 Normal | 0.000 |  |
| 2026-12-22 02:02:07 | Panadugama (Nilwala Ganga) | 3.10 | 🟢 Normal | -0.039 |  |
| 2026-12-22 02:01:52 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-22 02:01:09 | Padiyathalawa (Maduru Oya) | 0.99 | 🟢 Normal | 0.000 |  |
| 2026-12-22 02:01:07 | Deraniyagala (Kelani Ganga) | 9.53 | 🔴 Major Flood | -43.200 |  |
| 2026-12-22 02:01:06 | Nakkala (Kumbukkan Oya) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-22 02:00:39 | Magura (Kalu Ganga) | 1.16 | 🟢 Normal | -0.006 |  |
| 2026-12-22 02:00:10 | Peradeniya (Mahaweli Ganga) | 2.25 | 🟢 Normal | -0.020 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-22 01:04:07 | Nagalagam Street (Kelani Ganga) | 0.67 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-22 02:04:48 | Glencourse (Kelani Ganga) | 9.56 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-22 02:05:46 | Baddegama (Gin Ganga) | 1.10 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-22 02:09:30 | Kithulgala (Kelani Ganga) | 1.69 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-22 02:10:39 | Wellawaya (Kirindi Oya) | 0.98 | 🟢 Normal | 0.000 |  |
| 2026-12-22 02:01:06 | Nakkala (Kumbukkan Oya) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-22 02:02:16 | Moragaswewa (Deduru Oya) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-22 02:03:21 | Nawalapitiya (Mahaweli Ganga) | 1.04 | 🟢 Normal | 0.000 |  |
| 2026-12-22 02:01:52 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-21 18:04:54 | Galgamuwa (Mee Oya) | 0.35 | 🟢 Normal | 0.000 |  |
| 2026-12-22 01:10:16 | Hanwella (Kelani Ganga) | 1.08 | 🟢 Normal | 0.000 |  |
| 2026-12-22 02:01:09 | Padiyathalawa (Maduru Oya) | 0.99 | 🟢 Normal | 0.000 |  |
| 2026-12-22 01:00:15 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-22 02:02:48 | Dunamale (Aththanagalu Oya) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-22 02:03:29 | Katharagama (Menik Ganga) | 0.43 | 🟢 Normal | 0.000 |  |
| 2026-12-22 02:02:11 | Badalgama (Maha Oya) | 2.48 | 🟢 Normal | 0.000 |  |
| 2026-12-22 02:27:01 | Manampitiya (Mahaweli Ganga) | 2.33 | 🟢 Normal | 0.000 |  |
| 2026-12-22 02:04:37 | Thawalama (Gin Ganga) | 1.41 | 🟢 Normal | 0.000 |  |
| 2026-12-22 02:06:44 | Urawa (Nilwala Ganga) | 0.85 | 🟢 Normal | 0.000 |  |
| 2026-12-22 02:04:09 | Thalgahagoda (Nilwala Ganga) | 0.46 | 🟢 Normal | 0.000 |  |
| 2026-12-22 01:01:19 | Kuda Oya (Kirindi Oya) | 1.45 | 🟢 Normal | 0.000 |  |
| 2026-12-22 02:06:40 | Thanamalwila (Kirindi Oya) | 1.03 | 🟢 Normal | 0.000 |  |
| 2026-12-22 02:04:54 | Horowpothana (Yan Oya) | 2.11 | 🟢 Normal | -0.002 |  |
| 2026-12-22 02:11:35 | Holombuwa (Kelani Ganga) | 0.53 | 🟢 Normal | -0.005 |  |
| 2026-12-22 02:00:39 | Magura (Kalu Ganga) | 1.16 | 🟢 Normal | -0.006 |  |
| 2026-12-22 02:05:45 | Siyambalanduwa (Heda Oya) | 0.79 | 🟢 Normal | -0.010 |  |
| 2026-12-22 02:03:44 | Giriulla (Maha Oya) | 1.27 | 🟢 Normal | -0.010 |  |
| 2026-12-22 02:04:18 | Norwood (Kelani Ganga) | 0.70 | 🟢 Normal | -0.010 |  |
| 2026-12-22 01:02:51 | Ellagawa (Kalu Ganga) | 4.57 | 🟢 Normal | -0.010 |  |
| 2026-12-22 02:05:25 | Thaldena (Mahaweli Ganga) | 0.74 | 🟢 Normal | -0.010 |  |
| 2026-12-22 02:02:54 | Rathnapura (Kalu Ganga) | 1.09 | 🟢 Normal | -0.017 |  |
| 2026-12-22 02:00:10 | Peradeniya (Mahaweli Ganga) | 2.25 | 🟢 Normal | -0.020 |  |
| 2026-12-21 18:02:26 | Thanthirimale (Malwathu Oya) | 1.38 | 🟢 Normal | -0.020 |  |
| 2026-12-22 02:02:43 | Pitabeddara (Nilwala Ganga) | 1.00 | 🟢 Normal | -0.022 |  |
| 2026-12-22 01:45:37 | Putupaula (Kalu Ganga) | 0.44 | 🟢 Normal | -0.036 |  |
| 2026-12-22 02:02:07 | Panadugama (Nilwala Ganga) | 3.10 | 🟢 Normal | -0.039 |  |
| 2026-12-22 01:02:36 | Kalawellawa (Millakanda) (Kalu Ganga) | 1.90 | 🟢 Normal | -0.040 |  |
| 2026-12-21 18:03:03 | Weraganthota (Mahaweli Ganga) | -1.62 | 🟢 Normal | -0.041 |  |
| 2026-12-22 02:13:37 | Deraniyagala (Kelani Ganga) | 0.53 | 🟢 Normal | -43.200 |  |

## River Water Level Charts by Station

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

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

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)