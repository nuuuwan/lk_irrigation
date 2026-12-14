# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--14_22:31:45-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **342,665 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟠 Urawa — Minor Flood; 🟡 Manampitiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **36** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-14 22:31:45 | Thalgahagoda (Nilwala Ganga) | 0.55 | 🟢 Normal | -0.008 |  |
| 2026-12-14 22:17:53 | Kuda Oya (Kirindi Oya) | 1.51 | 🟢 Normal | 0.008 | 🔺 Rising |
| 2026-12-14 22:14:05 | Magura (Kalu Ganga) | 1.95 | 🟢 Normal | -0.009 |  |
| 2026-12-14 22:11:34 | Rathnapura (Kalu Ganga) | 1.97 | 🟢 Normal | 0.188 | 🔺 Rising |
| 2026-12-14 22:10:16 | Urawa (Nilwala Ganga) | 4.70 | 🟠 Minor Flood | 0.280 | 🔺 Rising |
| 2026-12-14 22:08:36 | Ellagawa (Kalu Ganga) | 5.14 | 🟢 Normal | -0.040 |  |
| 2026-12-14 22:06:10 | Katharagama (Menik Ganga) | -0.07 | 🟢 Normal | 0.000 |  |
| 2026-12-14 22:05:42 | Peradeniya (Mahaweli Ganga) | 3.40 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-14 22:05:29 | Manampitiya (Mahaweli Ganga) | 3.38 | 🟡 Alert | -0.048 |  |
| 2026-12-14 22:05:29 | Baddegama (Gin Ganga) | 2.00 | 🟢 Normal | 0.195 | 🔺 Rising |
| 2026-12-14 22:05:19 | Panadugama (Nilwala Ganga) | 3.28 | 🟢 Normal | -0.013 |  |
| 2026-12-14 22:05:16 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-14 22:05:15 | Dunamale (Aththanagalu Oya) | 1.44 | 🟢 Normal | 0.057 | 🔺 Rising |
| 2026-12-14 22:05:12 | Pitabeddara (Nilwala Ganga) | 2.12 | 🟢 Normal | 0.261 | 🔺 Rising |
| 2026-12-14 22:05:07 | Badalgama (Maha Oya) | 3.17 | 🟢 Normal | -0.019 |  |
| 2026-12-14 22:04:33 | Holombuwa (Kelani Ganga) | 1.90 | 🟢 Normal | 0.364 | 🔺 Rising |
| 2026-12-14 22:04:26 | Padiyathalawa (Maduru Oya) | 1.18 | 🟢 Normal | -0.020 |  |
| 2026-12-14 22:04:25 | Nawalapitiya (Mahaweli Ganga) | 1.31 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-14 22:04:12 | Deraniyagala (Kelani Ganga) | 0.94 | 🟢 Normal | 0.127 | 🔺 Rising |
| 2026-12-14 22:03:58 | Thanamalwila (Kirindi Oya) | 0.94 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-14 22:03:43 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.97 | 🟢 Normal | -0.014 |  |
| 2026-12-14 22:03:39 | Thawalama (Gin Ganga) | 1.81 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-14 22:03:35 | Nagalagam Street (Kelani Ganga) | 0.35 | 🟢 Normal | -0.046 |  |
| 2026-12-14 22:03:25 | Hanwella (Kelani Ganga) | 1.73 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-14 22:03:03 | Nakkala (Kumbukkan Oya) | 2.20 | 🟢 Normal | 0.475 | 🔺 Rising |
| 2026-12-14 22:02:41 | Giriulla (Maha Oya) | 1.93 | 🟢 Normal | 0.000 |  |
| 2026-12-14 22:02:28 | Norwood (Kelani Ganga) | 0.87 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-14 22:02:14 | Siyambalanduwa (Heda Oya) | 1.20 | 🟢 Normal | -0.041 |  |
| 2026-12-14 22:02:12 | Kithulgala (Kelani Ganga) | 1.83 | 🟢 Normal | -0.063 |  |
| 2026-12-14 22:01:49 | Horowpothana (Yan Oya) | 2.48 | 🟢 Normal | 0.000 |  |
| 2026-12-14 22:01:45 | Glencourse (Kelani Ganga) | 9.70 | 🟢 Normal | -0.061 |  |
| 2026-12-14 22:01:18 | Moraketiya (Walawe Ganga) | 1.85 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-14 22:00:50 | Moragaswewa (Deduru Oya) | 3.93 | 🟢 Normal | -0.022 |  |
| 2026-12-14 22:00:46 | Thaldena (Mahaweli Ganga) | 1.02 | 🟢 Normal | 0.044 | 🔺 Rising |
| 2026-12-14 22:00:44 | Putupaula (Kalu Ganga) | 0.57 | 🟢 Normal | -0.073 |  |
| 2026-12-14 22:00:27 | Wellawaya (Kirindi Oya) | 2.67 | 🟢 Normal | -0.233 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-14 22:10:16 | Urawa (Nilwala Ganga) | 4.70 | 🟠 Minor Flood | 0.280 | 🔺 Rising |
| 2026-12-14 22:05:29 | Manampitiya (Mahaweli Ganga) | 3.38 | 🟡 Alert | -0.048 |  |
| 2026-12-14 22:03:03 | Nakkala (Kumbukkan Oya) | 2.20 | 🟢 Normal | 0.475 | 🔺 Rising |
| 2026-12-14 22:04:33 | Holombuwa (Kelani Ganga) | 1.90 | 🟢 Normal | 0.364 | 🔺 Rising |
| 2026-12-14 22:05:12 | Pitabeddara (Nilwala Ganga) | 2.12 | 🟢 Normal | 0.261 | 🔺 Rising |
| 2026-12-14 22:05:29 | Baddegama (Gin Ganga) | 2.00 | 🟢 Normal | 0.195 | 🔺 Rising |
| 2026-12-14 22:11:34 | Rathnapura (Kalu Ganga) | 1.97 | 🟢 Normal | 0.188 | 🔺 Rising |
| 2026-12-14 22:04:12 | Deraniyagala (Kelani Ganga) | 0.94 | 🟢 Normal | 0.127 | 🔺 Rising |
| 2026-12-14 18:02:01 | Weraganthota (Mahaweli Ganga) | -0.72 | 🟢 Normal | 0.081 | 🔺 Rising |
| 2026-12-14 22:05:15 | Dunamale (Aththanagalu Oya) | 1.44 | 🟢 Normal | 0.057 | 🔺 Rising |
| 2026-12-14 22:00:46 | Thaldena (Mahaweli Ganga) | 1.02 | 🟢 Normal | 0.044 | 🔺 Rising |
| 2026-12-14 22:01:18 | Moraketiya (Walawe Ganga) | 1.85 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-14 22:05:42 | Peradeniya (Mahaweli Ganga) | 3.40 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-14 22:03:39 | Thawalama (Gin Ganga) | 1.81 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-14 22:02:28 | Norwood (Kelani Ganga) | 0.87 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-14 22:03:58 | Thanamalwila (Kirindi Oya) | 0.94 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-14 22:03:25 | Hanwella (Kelani Ganga) | 1.73 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-14 22:04:25 | Nawalapitiya (Mahaweli Ganga) | 1.31 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-14 22:17:53 | Kuda Oya (Kirindi Oya) | 1.51 | 🟢 Normal | 0.008 | 🔺 Rising |
| 2026-12-14 22:05:16 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-14 22:02:41 | Giriulla (Maha Oya) | 1.93 | 🟢 Normal | 0.000 |  |
| 2026-12-14 22:01:49 | Horowpothana (Yan Oya) | 2.48 | 🟢 Normal | 0.000 |  |
| 2026-12-14 18:04:34 | Galgamuwa (Mee Oya) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-14 22:06:10 | Katharagama (Menik Ganga) | -0.07 | 🟢 Normal | 0.000 |  |
| 2026-12-14 18:01:49 | Thanthirimale (Malwathu Oya) | 2.50 | 🟢 Normal | 0.000 |  |
| 2026-12-14 22:31:45 | Thalgahagoda (Nilwala Ganga) | 0.55 | 🟢 Normal | -0.008 |  |
| 2026-12-14 22:14:05 | Magura (Kalu Ganga) | 1.95 | 🟢 Normal | -0.009 |  |
| 2026-12-14 22:05:19 | Panadugama (Nilwala Ganga) | 3.28 | 🟢 Normal | -0.013 |  |
| 2026-12-14 22:03:43 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.97 | 🟢 Normal | -0.014 |  |
| 2026-12-14 22:05:07 | Badalgama (Maha Oya) | 3.17 | 🟢 Normal | -0.019 |  |
| 2026-12-14 22:04:26 | Padiyathalawa (Maduru Oya) | 1.18 | 🟢 Normal | -0.020 |  |
| 2026-12-14 22:00:50 | Moragaswewa (Deduru Oya) | 3.93 | 🟢 Normal | -0.022 |  |
| 2026-12-14 22:08:36 | Ellagawa (Kalu Ganga) | 5.14 | 🟢 Normal | -0.040 |  |
| 2026-12-14 22:02:14 | Siyambalanduwa (Heda Oya) | 1.20 | 🟢 Normal | -0.041 |  |
| 2026-12-14 22:03:35 | Nagalagam Street (Kelani Ganga) | 0.35 | 🟢 Normal | -0.046 |  |
| 2026-12-14 22:01:45 | Glencourse (Kelani Ganga) | 9.70 | 🟢 Normal | -0.061 |  |
| 2026-12-14 22:02:12 | Kithulgala (Kelani Ganga) | 1.83 | 🟢 Normal | -0.063 |  |
| 2026-12-14 22:00:44 | Putupaula (Kalu Ganga) | 0.57 | 🟢 Normal | -0.073 |  |
| 2026-12-14 22:00:27 | Wellawaya (Kirindi Oya) | 2.67 | 🟢 Normal | -0.233 |  |

## River Water Level Charts by Station

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)