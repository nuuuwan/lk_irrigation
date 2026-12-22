# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--23_04:26:42-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **350,032 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **20** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-23 04:26:42 | Kithulgala (Kelani Ganga) | 1.60 | 🟢 Normal | 0.025 | 🔺 Rising |
| 2026-12-23 04:21:23 | Thalgahagoda (Nilwala Ganga) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-23 04:21:22 | Thalgahagoda (Nilwala Ganga) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-23 04:17:06 | Horowpothana (Yan Oya) | 2.32 | 🟢 Normal | 0.000 |  |
| 2026-12-23 04:14:01 | Katharagama (Menik Ganga) | 0.42 | 🟢 Normal | 0.000 |  |
| 2026-12-23 04:13:13 | Rathnapura (Kalu Ganga) | 1.01 | 🟢 Normal | -0.026 |  |
| 2026-12-23 04:10:53 | Putupaula (Kalu Ganga) | 0.40 | 🟢 Normal | -0.037 |  |
| 2026-12-23 04:09:53 | Baddegama (Gin Ganga) | 1.55 | 🟢 Normal | 0.050 | 🔺 Rising |
| 2026-12-23 04:07:56 | Nakkala (Kumbukkan Oya) | 1.07 | 🟢 Normal | -0.734 |  |
| 2026-12-23 04:07:29 | Hanwella (Kelani Ganga) | 1.03 | 🟢 Normal | 0.057 | 🔺 Rising |
| 2026-12-23 04:07:18 | Manampitiya (Mahaweli Ganga) | 1.87 | 🟢 Normal | -0.028 |  |
| 2026-12-23 04:06:12 | Thaldena (Mahaweli Ganga) | 0.69 | 🟢 Normal | -0.011 |  |
| 2026-12-23 04:05:05 | Deraniyagala (Kelani Ganga) | 0.48 | 🟢 Normal | -0.020 |  |
| 2026-12-23 04:04:19 | Dunamale (Aththanagalu Oya) | 1.35 | 🟢 Normal | 0.012 | 🔺 Rising |
| 2026-12-23 04:03:44 | Badalgama (Maha Oya) | 2.41 | 🟢 Normal | -0.010 |  |
| 2026-12-23 04:03:35 | Moraketiya (Walawe Ganga) | 1.66 | 🟢 Normal | -0.010 |  |
| 2026-12-23 04:03:15 | Siyambalanduwa (Heda Oya) | 0.75 | 🟢 Normal | -0.010 |  |
| 2026-12-23 04:03:13 | Norwood (Kelani Ganga) | 0.68 | 🟢 Normal | 0.000 |  |
| 2026-12-23 04:03:06 | Panadugama (Nilwala Ganga) | 3.01 | 🟢 Normal | -0.013 |  |
| 2026-12-23 04:02:49 | Glencourse (Kelani Ganga) | 9.42 | 🟢 Normal | -0.110 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-23 04:01:57 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.04 | 🟢 Normal | 10.667 | 🔺 Rising |
| 2026-12-23 04:07:29 | Hanwella (Kelani Ganga) | 1.03 | 🟢 Normal | 0.057 | 🔺 Rising |
| 2026-12-23 04:09:53 | Baddegama (Gin Ganga) | 1.55 | 🟢 Normal | 0.050 | 🔺 Rising |
| 2026-12-23 04:26:42 | Kithulgala (Kelani Ganga) | 1.60 | 🟢 Normal | 0.025 | 🔺 Rising |
| 2026-12-23 04:00:17 | Wellawaya (Kirindi Oya) | 1.33 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-23 04:04:19 | Dunamale (Aththanagalu Oya) | 1.35 | 🟢 Normal | 0.012 | 🔺 Rising |
| 2026-12-23 03:02:14 | Peradeniya (Mahaweli Ganga) | 2.01 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-23 02:01:36 | Kuda Oya (Kirindi Oya) | 1.44 | 🟢 Normal | 0.005 | 🔺 Rising |
| 2026-12-23 04:01:25 | Moragaswewa (Deduru Oya) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-23 04:01:07 | Nawalapitiya (Mahaweli Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-23 03:03:23 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-23 04:02:25 | Giriulla (Maha Oya) | 1.21 | 🟢 Normal | 0.000 |  |
| 2026-12-23 04:17:06 | Horowpothana (Yan Oya) | 2.32 | 🟢 Normal | 0.000 |  |
| 2026-12-22 18:05:25 | Galgamuwa (Mee Oya) | 0.39 | 🟢 Normal | 0.000 |  |
| 2026-12-23 01:07:27 | Magura (Kalu Ganga) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-23 01:13:01 | Pitabeddara (Nilwala Ganga) | 1.08 | 🟢 Normal | 0.000 |  |
| 2026-12-23 04:03:13 | Norwood (Kelani Ganga) | 0.68 | 🟢 Normal | 0.000 |  |
| 2026-12-23 03:04:01 | Padiyathalawa (Maduru Oya) | 0.88 | 🟢 Normal | 0.000 |  |
| 2026-12-23 04:14:01 | Katharagama (Menik Ganga) | 0.42 | 🟢 Normal | 0.000 |  |
| 2026-12-23 04:02:26 | Holombuwa (Kelani Ganga) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-12-22 18:03:12 | Thanthirimale (Malwathu Oya) | 1.38 | 🟢 Normal | 0.000 |  |
| 2026-12-23 02:08:46 | Urawa (Nilwala Ganga) | 0.81 | 🟢 Normal | 0.000 |  |
| 2026-12-23 04:21:23 | Thalgahagoda (Nilwala Ganga) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-23 04:03:44 | Badalgama (Maha Oya) | 2.41 | 🟢 Normal | -0.010 |  |
| 2026-12-23 04:03:15 | Siyambalanduwa (Heda Oya) | 0.75 | 🟢 Normal | -0.010 |  |
| 2026-12-23 04:03:35 | Moraketiya (Walawe Ganga) | 1.66 | 🟢 Normal | -0.010 |  |
| 2026-12-23 04:01:36 | Thanamalwila (Kirindi Oya) | 1.26 | 🟢 Normal | -0.010 |  |
| 2026-12-23 04:06:12 | Thaldena (Mahaweli Ganga) | 0.69 | 🟢 Normal | -0.011 |  |
| 2026-12-23 04:02:07 | Ellagawa (Kalu Ganga) | 4.49 | 🟢 Normal | -0.011 |  |
| 2026-12-23 04:03:06 | Panadugama (Nilwala Ganga) | 3.01 | 🟢 Normal | -0.013 |  |
| 2026-12-23 04:05:05 | Deraniyagala (Kelani Ganga) | 0.48 | 🟢 Normal | -0.020 |  |
| 2026-12-22 18:00:17 | Weraganthota (Mahaweli Ganga) | -1.64 | 🟢 Normal | -0.020 |  |
| 2026-12-23 04:13:13 | Rathnapura (Kalu Ganga) | 1.01 | 🟢 Normal | -0.026 |  |
| 2026-12-23 04:07:18 | Manampitiya (Mahaweli Ganga) | 1.87 | 🟢 Normal | -0.028 |  |
| 2026-12-23 03:09:44 | Nagalagam Street (Kelani Ganga) | 0.58 | 🟢 Normal | -0.033 |  |
| 2026-12-23 04:10:53 | Putupaula (Kalu Ganga) | 0.40 | 🟢 Normal | -0.037 |  |
| 2026-12-23 03:07:09 | Thawalama (Gin Ganga) | 1.65 | 🟢 Normal | -0.038 |  |
| 2026-12-23 04:02:49 | Glencourse (Kelani Ganga) | 9.42 | 🟢 Normal | -0.110 |  |
| 2026-12-23 04:07:56 | Nakkala (Kumbukkan Oya) | 1.07 | 🟢 Normal | -0.734 |  |

## River Water Level Charts by Station

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)