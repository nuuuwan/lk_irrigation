# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--25_10:30:20-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **352,060 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **37** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-25 10:30:20 | Horowpothana (Yan Oya) | 2.21 | 🟢 Normal | 0.007 | 🔺 Rising |
| 2026-12-25 10:14:48 | Thalgahagoda (Nilwala Ganga) | 1.00 | 🟢 Normal | -0.020 |  |
| 2026-12-25 10:14:25 | Padiyathalawa (Maduru Oya) | 1.60 | 🟢 Normal | 0.132 | 🔺 Rising |
| 2026-12-25 10:11:25 | Pitabeddara (Nilwala Ganga) | 1.17 | 🟢 Normal | 0.000 |  |
| 2026-12-25 10:10:28 | Peradeniya (Mahaweli Ganga) | 2.40 | 🟢 Normal | 0.000 |  |
| 2026-12-25 10:10:02 | Katharagama (Menik Ganga) | 0.26 | 🟢 Normal | 0.000 |  |
| 2026-12-25 10:09:56 | Thawalama (Gin Ganga) | 1.58 | 🟢 Normal | -0.018 |  |
| 2026-12-25 10:09:54 | Baddegama (Gin Ganga) | 2.11 | 🟢 Normal | -0.010 |  |
| 2026-12-25 10:09:19 | Urawa (Nilwala Ganga) | 0.77 | 🟢 Normal | -0.015 |  |
| 2026-12-25 10:07:47 | Nagalagam Street (Kelani Ganga) | 0.21 | 🟢 Normal | -0.029 |  |
| 2026-12-25 10:07:43 | Holombuwa (Kelani Ganga) | 0.49 | 🟢 Normal | 0.000 |  |
| 2026-12-25 10:07:15 | Glencourse (Kelani Ganga) | 9.14 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-25 10:07:09 | Dunamale (Aththanagalu Oya) | 0.89 | 🟢 Normal | 0.000 |  |
| 2026-12-25 10:06:09 | Badalgama (Maha Oya) | 2.43 | 🟢 Normal | 0.000 |  |
| 2026-12-25 10:05:21 | Panadugama (Nilwala Ganga) | 3.98 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-25 10:05:09 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-25 10:05:09 | Putupaula (Kalu Ganga) | 0.37 | 🟢 Normal | -0.070 |  |
| 2026-12-25 10:04:55 | Magura (Kalu Ganga) | 1.90 | 🟢 Normal | -0.064 |  |
| 2026-12-25 10:04:47 | Norwood (Kelani Ganga) | 0.71 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-25 10:04:28 | Giriulla (Maha Oya) | 1.22 | 🟢 Normal | -0.011 |  |
| 2026-12-25 10:04:23 | Ellagawa (Kalu Ganga) | 4.66 | 🟢 Normal | -0.010 |  |
| 2026-12-25 10:04:13 | Galgamuwa (Mee Oya) | 0.28 | 🟢 Normal | 0.000 |  |
| 2026-12-25 10:03:30 | Deraniyagala (Kelani Ganga) | 0.49 | 🟢 Normal | 0.061 | 🔺 Rising |
| 2026-12-25 10:03:26 | Hanwella (Kelani Ganga) | 0.86 | 🟢 Normal | 0.000 |  |
| 2026-12-25 10:02:55 | Hanwella (Kelani Ganga) | 0.86 | 🟢 Normal | 0.000 |  |
| 2026-12-25 10:02:40 | Rathnapura (Kalu Ganga) | 1.17 | 🟢 Normal | -0.011 |  |
| 2026-12-25 10:01:58 | Kithulgala (Kelani Ganga) | 1.45 | 🟢 Normal | -0.113 |  |
| 2026-12-25 10:01:52 | Manampitiya (Mahaweli Ganga) | 2.93 | 🟢 Normal | 0.364 | 🔺 Rising |
| 2026-12-25 10:01:50 | Siyambalanduwa (Heda Oya) | 2.49 | 🟢 Normal | -0.558 |  |
| 2026-12-25 10:01:48 | Moraketiya (Walawe Ganga) | 1.60 | 🟢 Normal | 0.000 |  |
| 2026-12-25 10:01:42 | Wellawaya (Kirindi Oya) | 1.39 | 🟢 Normal | 0.000 |  |
| 2026-12-25 10:01:22 | Moragaswewa (Deduru Oya) | 1.20 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-25 10:01:18 | Nawalapitiya (Mahaweli Ganga) | 1.11 | 🟢 Normal | 0.000 |  |
| 2026-12-25 10:01:11 | Thanamalwila (Kirindi Oya) | 1.29 | 🟢 Normal | -0.010 |  |
| 2026-12-25 10:01:06 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.80 | 🟢 Normal | 0.000 |  |
| 2026-12-25 10:00:26 | Nakkala (Kumbukkan Oya) | 1.96 | 🟢 Normal | -0.141 |  |
| 2026-12-25 10:00:25 | Weraganthota (Mahaweli Ganga) | 0.95 | 🟢 Normal | 0.010 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-25 10:01:52 | Manampitiya (Mahaweli Ganga) | 2.93 | 🟢 Normal | 0.364 | 🔺 Rising |
| 2026-12-25 10:14:25 | Padiyathalawa (Maduru Oya) | 1.60 | 🟢 Normal | 0.132 | 🔺 Rising |
| 2026-12-25 10:03:30 | Deraniyagala (Kelani Ganga) | 0.49 | 🟢 Normal | 0.061 | 🔺 Rising |
| 2026-12-25 10:07:15 | Glencourse (Kelani Ganga) | 9.14 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-25 10:05:21 | Panadugama (Nilwala Ganga) | 3.98 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-25 10:04:47 | Norwood (Kelani Ganga) | 0.71 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-25 10:00:25 | Weraganthota (Mahaweli Ganga) | 0.95 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-25 10:01:22 | Moragaswewa (Deduru Oya) | 1.20 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-25 10:30:20 | Horowpothana (Yan Oya) | 2.21 | 🟢 Normal | 0.007 | 🔺 Rising |
| 2026-12-25 10:01:42 | Wellawaya (Kirindi Oya) | 1.39 | 🟢 Normal | 0.000 |  |
| 2026-12-25 10:01:18 | Nawalapitiya (Mahaweli Ganga) | 1.11 | 🟢 Normal | 0.000 |  |
| 2026-12-25 10:05:09 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-25 10:04:13 | Galgamuwa (Mee Oya) | 0.28 | 🟢 Normal | 0.000 |  |
| 2026-12-25 10:11:25 | Pitabeddara (Nilwala Ganga) | 1.17 | 🟢 Normal | 0.000 |  |
| 2026-12-25 10:03:26 | Hanwella (Kelani Ganga) | 0.86 | 🟢 Normal | 0.000 |  |
| 2026-12-25 10:01:48 | Moraketiya (Walawe Ganga) | 1.60 | 🟢 Normal | 0.000 |  |
| 2026-12-25 10:07:09 | Dunamale (Aththanagalu Oya) | 0.89 | 🟢 Normal | 0.000 |  |
| 2026-12-25 10:10:02 | Katharagama (Menik Ganga) | 0.26 | 🟢 Normal | 0.000 |  |
| 2026-12-25 10:06:09 | Badalgama (Maha Oya) | 2.43 | 🟢 Normal | 0.000 |  |
| 2026-12-25 10:07:43 | Holombuwa (Kelani Ganga) | 0.49 | 🟢 Normal | 0.000 |  |
| 2026-12-25 09:01:30 | Thanthirimale (Malwathu Oya) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-25 10:10:28 | Peradeniya (Mahaweli Ganga) | 2.40 | 🟢 Normal | 0.000 |  |
| 2026-12-25 09:00:21 | Kuda Oya (Kirindi Oya) | 1.40 | 🟢 Normal | 0.000 |  |
| 2026-12-25 10:01:06 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.80 | 🟢 Normal | 0.000 |  |
| 2026-12-25 10:04:23 | Ellagawa (Kalu Ganga) | 4.66 | 🟢 Normal | -0.010 |  |
| 2026-12-25 10:09:54 | Baddegama (Gin Ganga) | 2.11 | 🟢 Normal | -0.010 |  |
| 2026-12-25 10:01:11 | Thanamalwila (Kirindi Oya) | 1.29 | 🟢 Normal | -0.010 |  |
| 2026-12-25 10:04:28 | Giriulla (Maha Oya) | 1.22 | 🟢 Normal | -0.011 |  |
| 2026-12-25 10:02:40 | Rathnapura (Kalu Ganga) | 1.17 | 🟢 Normal | -0.011 |  |
| 2026-12-25 10:09:19 | Urawa (Nilwala Ganga) | 0.77 | 🟢 Normal | -0.015 |  |
| 2026-12-25 10:09:56 | Thawalama (Gin Ganga) | 1.58 | 🟢 Normal | -0.018 |  |
| 2026-12-25 10:14:48 | Thalgahagoda (Nilwala Ganga) | 1.00 | 🟢 Normal | -0.020 |  |
| 2026-12-25 10:07:47 | Nagalagam Street (Kelani Ganga) | 0.21 | 🟢 Normal | -0.029 |  |
| 2026-12-25 10:04:55 | Magura (Kalu Ganga) | 1.90 | 🟢 Normal | -0.064 |  |
| 2026-12-25 10:05:09 | Putupaula (Kalu Ganga) | 0.37 | 🟢 Normal | -0.070 |  |
| 2026-12-25 10:01:58 | Kithulgala (Kelani Ganga) | 1.45 | 🟢 Normal | -0.113 |  |
| 2026-12-25 10:00:26 | Nakkala (Kumbukkan Oya) | 1.96 | 🟢 Normal | -0.141 |  |
| 2026-12-25 09:01:51 | Thaldena (Mahaweli Ganga) | 1.74 | 🟢 Normal | -0.170 |  |
| 2026-12-25 10:01:50 | Siyambalanduwa (Heda Oya) | 2.49 | 🟢 Normal | -0.558 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)