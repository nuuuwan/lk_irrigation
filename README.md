# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--10_04:33:20-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **338,397 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟠 Manampitiya — Minor Flood; 🟠 Moragaswewa — Minor Flood; 🟡 Thanthirimale — Alert; 🟡 Thalgahagoda — Alert; 🟡 Horowpothana — Alert…
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **33** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-10 04:33:20 | Panadugama (Nilwala Ganga) | 4.15 | 🟢 Normal | -0.050 |  |
| 2026-12-10 04:28:48 | Putupaula (Kalu Ganga) | 0.70 | 🟢 Normal | 0.062 | 🔺 Rising |
| 2026-12-10 04:25:56 | Magura (Kalu Ganga) | 1.57 | 🟢 Normal | -0.008 |  |
| 2026-12-10 04:19:33 | Thawalama (Gin Ganga) | 1.78 | 🟢 Normal | 0.008 | 🔺 Rising |
| 2026-12-10 04:18:21 | Katharagama (Menik Ganga) | 1.90 | 🟢 Normal | 0.000 |  |
| 2026-12-10 04:15:35 | Nagalagam Street (Kelani Ganga) | 0.85 | 🟢 Normal | 0.000 |  |
| 2026-12-10 04:13:05 | Horowpothana (Yan Oya) | 7.32 | 🟡 Alert | -0.027 |  |
| 2026-12-10 04:08:58 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.77 | 🟢 Normal | 0.045 | 🔺 Rising |
| 2026-12-10 04:06:07 | Holombuwa (Kelani Ganga) | 1.26 | 🟢 Normal | 0.000 |  |
| 2026-12-10 04:06:01 | Badalgama (Maha Oya) | 4.18 | 🟢 Normal | -0.048 |  |
| 2026-12-10 04:05:35 | Baddegama (Gin Ganga) | 1.38 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-10 04:05:10 | Rathnapura (Kalu Ganga) | 2.22 | 🟢 Normal | -0.089 |  |
| 2026-12-10 04:05:01 | Thaldena (Mahaweli Ganga) | 1.54 | 🟢 Normal | -0.020 |  |
| 2026-12-10 04:04:49 | Pitabeddara (Nilwala Ganga) | 1.31 | 🟢 Normal | 0.000 |  |
| 2026-12-10 04:04:11 | Urawa (Nilwala Ganga) | 0.84 | 🟢 Normal | 0.000 |  |
| 2026-12-10 04:03:51 | Moragaswewa (Deduru Oya) | 6.45 | 🟠 Minor Flood | -0.055 |  |
| 2026-12-10 04:03:44 | Deraniyagala (Kelani Ganga) | 0.63 | 🟢 Normal | -0.020 |  |
| 2026-12-10 04:03:40 | Giriulla (Maha Oya) | 3.23 | 🟢 Normal | -0.040 |  |
| 2026-12-10 04:03:32 | Wellawaya (Kirindi Oya) | 1.23 | 🟢 Normal | -0.020 |  |
| 2026-12-10 04:03:30 | Nawalapitiya (Mahaweli Ganga) | 1.45 | 🟢 Normal | -0.019 |  |
| 2026-12-10 04:03:18 | Hanwella (Kelani Ganga) | 2.36 | 🟢 Normal | 0.053 | 🔺 Rising |
| 2026-12-10 04:03:05 | Siyambalanduwa (Heda Oya) | 1.87 | 🟢 Normal | 34.560 | 🔺 Rising |
| 2026-12-10 04:02:50 | Yaka Wewa (Ma Oya) | 0.61 | 🟢 Normal | -0.005 |  |
| 2026-12-10 04:02:34 | Norwood (Kelani Ganga) | 0.92 | 🟢 Normal | -0.010 |  |
| 2026-12-10 04:02:33 | Ellagawa (Kalu Ganga) | 5.88 | 🟢 Normal | -0.025 |  |
| 2026-12-10 04:02:00 | Thanamalwila (Kirindi Oya) | 1.72 | 🟢 Normal | -0.022 |  |
| 2026-12-10 04:01:54 | Kithulgala (Kelani Ganga) | 1.87 | 🟢 Normal | 0.000 |  |
| 2026-12-10 04:01:41 | Moraketiya (Walawe Ganga) | 2.58 | 🟢 Normal | -0.020 |  |
| 2026-12-10 04:01:38 | Peradeniya (Mahaweli Ganga) | 3.44 | 🟢 Normal | -0.080 |  |
| 2026-12-10 04:01:03 | Nakkala (Kumbukkan Oya) | 2.35 | 🟢 Normal | 0.058 | 🔺 Rising |
| 2026-12-10 04:00:56 | Thalgahagoda (Nilwala Ganga) | 1.58 | 🟡 Alert | -0.016 |  |
| 2026-12-10 04:00:27 | Glencourse (Kelani Ganga) | 10.49 | 🟢 Normal | -0.073 |  |
| 2026-12-10 04:00:10 | Siyambalanduwa (Heda Oya) | 0.19 | 🟢 Normal | 34.560 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-09 18:09:04 | Manampitiya (Mahaweli Ganga) | 5.71 | 🟠 Minor Flood | 0.010 | 🔺 Rising |
| 2026-12-10 04:03:51 | Moragaswewa (Deduru Oya) | 6.45 | 🟠 Minor Flood | -0.055 |  |
| 2026-12-09 18:01:23 | Thanthirimale (Malwathu Oya) | 5.26 | 🟡 Alert | 0.020 | 🔺 Rising |
| 2026-12-10 04:00:56 | Thalgahagoda (Nilwala Ganga) | 1.58 | 🟡 Alert | -0.016 |  |
| 2026-12-10 04:13:05 | Horowpothana (Yan Oya) | 7.32 | 🟡 Alert | -0.027 |  |
| 2026-12-09 18:02:25 | Galgamuwa (Mee Oya) | 5.18 | 🟡 Alert | -0.118 |  |
| 2026-12-10 04:03:05 | Siyambalanduwa (Heda Oya) | 1.87 | 🟢 Normal | 34.560 | 🔺 Rising |
| 2026-12-10 04:28:48 | Putupaula (Kalu Ganga) | 0.70 | 🟢 Normal | 0.062 | 🔺 Rising |
| 2026-12-10 04:01:03 | Nakkala (Kumbukkan Oya) | 2.35 | 🟢 Normal | 0.058 | 🔺 Rising |
| 2026-12-10 04:03:18 | Hanwella (Kelani Ganga) | 2.36 | 🟢 Normal | 0.053 | 🔺 Rising |
| 2026-12-10 04:08:58 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.77 | 🟢 Normal | 0.045 | 🔺 Rising |
| 2026-12-10 04:05:35 | Baddegama (Gin Ganga) | 1.38 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-10 04:19:33 | Thawalama (Gin Ganga) | 1.78 | 🟢 Normal | 0.008 | 🔺 Rising |
| 2026-12-10 04:01:54 | Kithulgala (Kelani Ganga) | 1.87 | 🟢 Normal | 0.000 |  |
| 2026-12-10 04:04:49 | Pitabeddara (Nilwala Ganga) | 1.31 | 🟢 Normal | 0.000 |  |
| 2026-12-10 03:01:15 | Padiyathalawa (Maduru Oya) | 2.00 | 🟢 Normal | 0.000 |  |
| 2026-12-10 04:15:35 | Nagalagam Street (Kelani Ganga) | 0.85 | 🟢 Normal | 0.000 |  |
| 2026-12-10 04:18:21 | Katharagama (Menik Ganga) | 1.90 | 🟢 Normal | 0.000 |  |
| 2026-12-10 04:06:07 | Holombuwa (Kelani Ganga) | 1.26 | 🟢 Normal | 0.000 |  |
| 2026-12-10 04:04:11 | Urawa (Nilwala Ganga) | 0.84 | 🟢 Normal | 0.000 |  |
| 2026-12-10 04:02:50 | Yaka Wewa (Ma Oya) | 0.61 | 🟢 Normal | -0.005 |  |
| 2026-12-10 04:25:56 | Magura (Kalu Ganga) | 1.57 | 🟢 Normal | -0.008 |  |
| 2026-12-10 04:02:34 | Norwood (Kelani Ganga) | 0.92 | 🟢 Normal | -0.010 |  |
| 2026-12-10 03:07:39 | Kuda Oya (Kirindi Oya) | 1.87 | 🟢 Normal | -0.018 |  |
| 2026-12-10 04:03:30 | Nawalapitiya (Mahaweli Ganga) | 1.45 | 🟢 Normal | -0.019 |  |
| 2026-12-10 04:03:44 | Deraniyagala (Kelani Ganga) | 0.63 | 🟢 Normal | -0.020 |  |
| 2026-12-10 04:03:32 | Wellawaya (Kirindi Oya) | 1.23 | 🟢 Normal | -0.020 |  |
| 2026-12-10 04:01:41 | Moraketiya (Walawe Ganga) | 2.58 | 🟢 Normal | -0.020 |  |
| 2026-12-10 04:05:01 | Thaldena (Mahaweli Ganga) | 1.54 | 🟢 Normal | -0.020 |  |
| 2026-12-10 04:02:00 | Thanamalwila (Kirindi Oya) | 1.72 | 🟢 Normal | -0.022 |  |
| 2026-12-10 04:02:33 | Ellagawa (Kalu Ganga) | 5.88 | 🟢 Normal | -0.025 |  |
| 2026-12-10 03:01:54 | Dunamale (Aththanagalu Oya) | 2.23 | 🟢 Normal | -0.034 |  |
| 2026-12-10 04:03:40 | Giriulla (Maha Oya) | 3.23 | 🟢 Normal | -0.040 |  |
| 2026-12-10 04:06:01 | Badalgama (Maha Oya) | 4.18 | 🟢 Normal | -0.048 |  |
| 2026-12-10 04:33:20 | Panadugama (Nilwala Ganga) | 4.15 | 🟢 Normal | -0.050 |  |
| 2026-12-10 04:00:27 | Glencourse (Kelani Ganga) | 10.49 | 🟢 Normal | -0.073 |  |
| 2026-12-10 04:01:38 | Peradeniya (Mahaweli Ganga) | 3.44 | 🟢 Normal | -0.080 |  |
| 2026-12-10 04:05:10 | Rathnapura (Kalu Ganga) | 2.22 | 🟢 Normal | -0.089 |  |
| 2026-12-09 18:01:31 | Weraganthota (Mahaweli Ganga) | 3.95 | 🟢 Normal | -0.278 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)