# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--07_15:20:07-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **336,144 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟠 Manampitiya — Minor Flood; 🟠 Thalgahagoda — Minor Flood; 🟡 Horowpothana — Alert; 🟡 Panadugama — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **39** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-07 15:20:07 | Urawa (Nilwala Ganga) | 1.05 | 🟢 Normal | -0.009 |  |
| 2026-12-07 15:19:52 | Panadugama (Nilwala Ganga) | 5.80 | 🟡 Alert | -0.036 |  |
| 2026-12-07 15:09:25 | Manampitiya (Mahaweli Ganga) | 5.03 | 🟠 Minor Flood | 0.105 | 🔺 Rising |
| 2026-12-07 15:08:50 | Rathnapura (Kalu Ganga) | 1.87 | 🟢 Normal | -0.020 |  |
| 2026-12-07 15:07:47 | Magura (Kalu Ganga) | 1.99 | 🟢 Normal | -0.038 |  |
| 2026-12-07 15:06:56 | Horowpothana (Yan Oya) | 6.17 | 🟡 Alert | 0.031 | 🔺 Rising |
| 2026-12-07 15:06:12 | Holombuwa (Kelani Ganga) | 2.94 | 🟢 Normal | 0.265 | 🔺 Rising |
| 2026-12-07 15:06:07 | Thanamalwila (Kirindi Oya) | 1.41 | 🟢 Normal | 0.000 |  |
| 2026-12-07 15:05:47 | Putupaula (Kalu Ganga) | 0.97 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-07 15:05:25 | Norwood (Kelani Ganga) | 0.95 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-07 15:05:10 | Galgamuwa (Mee Oya) | 1.55 | 🟢 Normal | 0.126 | 🔺 Rising |
| 2026-12-07 15:04:05 | Badalgama (Maha Oya) | 3.40 | 🟢 Normal | 0.000 |  |
| 2026-12-07 15:04:04 | Padiyathalawa (Maduru Oya) | 1.98 | 🟢 Normal | -0.022 |  |
| 2026-12-07 15:03:42 | Wellawaya (Kirindi Oya) | 1.21 | 🟢 Normal | -0.010 |  |
| 2026-12-07 15:03:40 | Nawalapitiya (Mahaweli Ganga) | 1.63 | 🟢 Normal | -0.019 |  |
| 2026-12-07 15:03:22 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.27 | 🟢 Normal | -0.030 |  |
| 2026-12-07 15:03:20 | Hanwella (Kelani Ganga) | 2.23 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-07 15:02:57 | Moraketiya (Walawe Ganga) | 1.90 | 🟢 Normal | 0.000 |  |
| 2026-12-07 15:02:51 | Kithulgala (Kelani Ganga) | 2.07 | 🟢 Normal | -0.082 |  |
| 2026-12-07 15:02:41 | Katharagama (Menik Ganga) | 0.30 | 🟢 Normal | -0.044 |  |
| 2026-12-07 15:02:34 | Glencourse (Kelani Ganga) | 10.96 | 🟢 Normal | 0.233 | 🔺 Rising |
| 2026-12-07 15:02:26 | Thaldena (Mahaweli Ganga) | 1.55 | 🟢 Normal | 0.197 | 🔺 Rising |
| 2026-12-07 15:02:23 | Thawalama (Gin Ganga) | 2.10 | 🟢 Normal | 0.083 | 🔺 Rising |
| 2026-12-07 15:02:17 | Nagalagam Street (Kelani Ganga) | 0.55 | 🟢 Normal | -0.030 |  |
| 2026-12-07 15:02:12 | Ellagawa (Kalu Ganga) | 5.80 | 🟢 Normal | -0.020 |  |
| 2026-12-07 15:02:00 | Baddegama (Gin Ganga) | 2.63 | 🟢 Normal | -0.021 |  |
| 2026-12-07 15:01:52 | Deraniyagala (Kelani Ganga) | 0.98 | 🟢 Normal | -0.045 |  |
| 2026-12-07 15:01:50 | Moragaswewa (Deduru Oya) | 3.69 | 🟢 Normal | 0.045 | 🔺 Rising |
| 2026-12-07 15:01:30 | Dunamale (Aththanagalu Oya) | 2.01 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-07 15:01:29 | Giriulla (Maha Oya) | 3.15 | 🟢 Normal | 0.477 | 🔺 Rising |
| 2026-12-07 15:01:23 | Nakkala (Kumbukkan Oya) | 2.06 | 🟢 Normal | -0.010 |  |
| 2026-12-07 15:01:21 | Yaka Wewa (Ma Oya) | 0.72 | 🟢 Normal | -0.020 |  |
| 2026-12-07 15:01:20 | Pitabeddara (Nilwala Ganga) | 1.65 | 🟢 Normal | -0.022 |  |
| 2026-12-07 15:01:12 | Kuda Oya (Kirindi Oya) | 1.69 | 🟢 Normal | 0.022 | 🔺 Rising |
| 2026-12-07 15:01:10 | Peradeniya (Mahaweli Ganga) | 4.55 | 🟢 Normal | -0.056 |  |
| 2026-12-07 15:01:06 | Thalgahagoda (Nilwala Ganga) | 1.70 | 🟠 Minor Flood | 0.000 |  |
| 2026-12-07 15:00:42 | Thanthirimale (Malwathu Oya) | 1.89 | 🟢 Normal | -0.040 |  |
| 2026-12-07 15:00:17 | Weraganthota (Mahaweli Ganga) | 2.90 | 🟢 Normal | 0.065 | 🔺 Rising |
| 2026-12-07 15:00:12 | Siyambalanduwa (Heda Oya) | 2.50 | 🟢 Normal | -0.113 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-07 15:09:25 | Manampitiya (Mahaweli Ganga) | 5.03 | 🟠 Minor Flood | 0.105 | 🔺 Rising |
| 2026-12-07 15:01:06 | Thalgahagoda (Nilwala Ganga) | 1.70 | 🟠 Minor Flood | 0.000 |  |
| 2026-12-07 15:06:56 | Horowpothana (Yan Oya) | 6.17 | 🟡 Alert | 0.031 | 🔺 Rising |
| 2026-12-07 15:19:52 | Panadugama (Nilwala Ganga) | 5.80 | 🟡 Alert | -0.036 |  |
| 2026-12-07 15:01:29 | Giriulla (Maha Oya) | 3.15 | 🟢 Normal | 0.477 | 🔺 Rising |
| 2026-12-07 15:06:12 | Holombuwa (Kelani Ganga) | 2.94 | 🟢 Normal | 0.265 | 🔺 Rising |
| 2026-12-07 15:02:34 | Glencourse (Kelani Ganga) | 10.96 | 🟢 Normal | 0.233 | 🔺 Rising |
| 2026-12-07 15:02:26 | Thaldena (Mahaweli Ganga) | 1.55 | 🟢 Normal | 0.197 | 🔺 Rising |
| 2026-12-07 15:05:10 | Galgamuwa (Mee Oya) | 1.55 | 🟢 Normal | 0.126 | 🔺 Rising |
| 2026-12-07 15:02:23 | Thawalama (Gin Ganga) | 2.10 | 🟢 Normal | 0.083 | 🔺 Rising |
| 2026-12-07 15:00:17 | Weraganthota (Mahaweli Ganga) | 2.90 | 🟢 Normal | 0.065 | 🔺 Rising |
| 2026-12-07 15:01:50 | Moragaswewa (Deduru Oya) | 3.69 | 🟢 Normal | 0.045 | 🔺 Rising |
| 2026-12-07 15:03:20 | Hanwella (Kelani Ganga) | 2.23 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-07 15:01:12 | Kuda Oya (Kirindi Oya) | 1.69 | 🟢 Normal | 0.022 | 🔺 Rising |
| 2026-12-07 15:01:30 | Dunamale (Aththanagalu Oya) | 2.01 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-07 15:05:25 | Norwood (Kelani Ganga) | 0.95 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-07 15:05:47 | Putupaula (Kalu Ganga) | 0.97 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-07 15:02:57 | Moraketiya (Walawe Ganga) | 1.90 | 🟢 Normal | 0.000 |  |
| 2026-12-07 15:04:05 | Badalgama (Maha Oya) | 3.40 | 🟢 Normal | 0.000 |  |
| 2026-12-07 15:06:07 | Thanamalwila (Kirindi Oya) | 1.41 | 🟢 Normal | 0.000 |  |
| 2026-12-07 15:20:07 | Urawa (Nilwala Ganga) | 1.05 | 🟢 Normal | -0.009 |  |
| 2026-12-07 15:03:42 | Wellawaya (Kirindi Oya) | 1.21 | 🟢 Normal | -0.010 |  |
| 2026-12-07 15:01:23 | Nakkala (Kumbukkan Oya) | 2.06 | 🟢 Normal | -0.010 |  |
| 2026-12-07 15:03:40 | Nawalapitiya (Mahaweli Ganga) | 1.63 | 🟢 Normal | -0.019 |  |
| 2026-12-07 15:08:50 | Rathnapura (Kalu Ganga) | 1.87 | 🟢 Normal | -0.020 |  |
| 2026-12-07 15:01:21 | Yaka Wewa (Ma Oya) | 0.72 | 🟢 Normal | -0.020 |  |
| 2026-12-07 15:02:12 | Ellagawa (Kalu Ganga) | 5.80 | 🟢 Normal | -0.020 |  |
| 2026-12-07 15:02:00 | Baddegama (Gin Ganga) | 2.63 | 🟢 Normal | -0.021 |  |
| 2026-12-07 15:01:20 | Pitabeddara (Nilwala Ganga) | 1.65 | 🟢 Normal | -0.022 |  |
| 2026-12-07 15:04:04 | Padiyathalawa (Maduru Oya) | 1.98 | 🟢 Normal | -0.022 |  |
| 2026-12-07 15:03:22 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.27 | 🟢 Normal | -0.030 |  |
| 2026-12-07 15:02:17 | Nagalagam Street (Kelani Ganga) | 0.55 | 🟢 Normal | -0.030 |  |
| 2026-12-07 15:07:47 | Magura (Kalu Ganga) | 1.99 | 🟢 Normal | -0.038 |  |
| 2026-12-07 15:00:42 | Thanthirimale (Malwathu Oya) | 1.89 | 🟢 Normal | -0.040 |  |
| 2026-12-07 15:02:41 | Katharagama (Menik Ganga) | 0.30 | 🟢 Normal | -0.044 |  |
| 2026-12-07 15:01:52 | Deraniyagala (Kelani Ganga) | 0.98 | 🟢 Normal | -0.045 |  |
| 2026-12-07 15:01:10 | Peradeniya (Mahaweli Ganga) | 4.55 | 🟢 Normal | -0.056 |  |
| 2026-12-07 15:02:51 | Kithulgala (Kelani Ganga) | 2.07 | 🟢 Normal | -0.082 |  |
| 2026-12-07 15:00:12 | Siyambalanduwa (Heda Oya) | 2.50 | 🟢 Normal | -0.113 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)