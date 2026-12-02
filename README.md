# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--03_03:27:16-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **332,070 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Dunamale — Alert; 🟡 Panadugama — Alert; 🟡 Magura — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **33** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-03 03:27:16 | Panadugama (Nilwala Ganga) | 5.42 | 🟡 Alert | 0.010 | 🔺 Rising |
| 2026-12-03 03:07:35 | Holombuwa (Kelani Ganga) | 1.11 | 🟢 Normal | -0.045 |  |
| 2026-12-03 03:07:11 | Baddegama (Gin Ganga) | 2.64 | 🟢 Normal | 0.044 | 🔺 Rising |
| 2026-12-03 03:06:35 | Dunamale (Aththanagalu Oya) | 3.55 | 🟡 Alert | 0.050 | 🔺 Rising |
| 2026-12-03 03:06:33 | Peradeniya (Mahaweli Ganga) | 3.25 | 🟢 Normal | -0.066 |  |
| 2026-12-03 03:06:30 | Kithulgala (Kelani Ganga) | 1.70 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-03 03:06:16 | Badalgama (Maha Oya) | 3.22 | 🟢 Normal | 0.212 | 🔺 Rising |
| 2026-12-03 03:06:09 | Rathnapura (Kalu Ganga) | 2.67 | 🟢 Normal | -0.077 |  |
| 2026-12-03 03:05:41 | Padiyathalawa (Maduru Oya) | 1.26 | 🟢 Normal | 0.037 | 🔺 Rising |
| 2026-12-03 03:05:35 | Norwood (Kelani Ganga) | 0.94 | 🟢 Normal | -0.048 |  |
| 2026-12-03 03:05:27 | Nagalagam Street (Kelani Ganga) | 0.67 | 🟢 Normal | 0.000 |  |
| 2026-12-03 03:05:07 | Hanwella (Kelani Ganga) | 3.64 | 🟢 Normal | 0.086 | 🔺 Rising |
| 2026-12-03 03:04:54 | Thalgahagoda (Nilwala Ganga) | 1.23 | 🟢 Normal | 0.051 | 🔺 Rising |
| 2026-12-03 03:04:44 | Manampitiya (Mahaweli Ganga) | 1.98 | 🟢 Normal | 0.033 | 🔺 Rising |
| 2026-12-03 03:04:20 | Siyambalanduwa (Heda Oya) | 0.72 | 🟢 Normal | -0.010 |  |
| 2026-12-03 03:03:58 | Giriulla (Maha Oya) | 3.32 | 🟢 Normal | 0.321 | 🔺 Rising |
| 2026-12-03 03:03:53 | Nawalapitiya (Mahaweli Ganga) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-12-03 03:03:49 | Yaka Wewa (Ma Oya) | 3.15 | 🟢 Normal | 0.048 | 🔺 Rising |
| 2026-12-03 03:03:27 | Thaldena (Mahaweli Ganga) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-03 03:03:18 | Deraniyagala (Kelani Ganga) | 0.78 | 🟢 Normal | -0.155 |  |
| 2026-12-03 03:02:37 | Glencourse (Kelani Ganga) | 11.64 | 🟢 Normal | -0.167 |  |
| 2026-12-03 03:02:36 | Nakkala (Kumbukkan Oya) | 0.98 | 🟢 Normal | -0.019 |  |
| 2026-12-03 03:01:27 | Wellawaya (Kirindi Oya) | 1.52 | 🟢 Normal | -0.020 |  |
| 2026-12-03 03:01:20 | Ellagawa (Kalu Ganga) | 6.05 | 🟢 Normal | -0.030 |  |
| 2026-12-03 03:01:11 | Katharagama (Menik Ganga) | 0.32 | 🟢 Normal | 0.000 |  |
| 2026-12-03 03:01:05 | Moragaswewa (Deduru Oya) | 0.41 | 🟢 Normal | 0.000 |  |
| 2026-12-03 03:00:59 | Moraketiya (Walawe Ganga) | 2.40 | 🟢 Normal | 0.000 |  |
| 2026-12-03 03:00:35 | Horowpothana (Yan Oya) | 4.83 | 🟢 Normal | -0.269 |  |
| 2026-12-03 03:00:10 | Thawalama (Gin Ganga) | 2.75 | 🟢 Normal | 0.000 |  |
| 2026-12-03 02:59:36 | Thawalama (Gin Ganga) | 2.75 | 🟢 Normal | 0.000 |  |
| 2026-12-03 02:56:07 | Horowpothana (Yan Oya) | 4.85 | 🟢 Normal | -0.269 |  |
| 2026-12-03 02:55:37 | Horowpothana (Yan Oya) | 4.87 | 🟢 Normal | -0.269 |  |
| 2026-12-03 02:51:39 | Deraniyagala (Kelani Ganga) | 0.81 | 🟢 Normal | -0.155 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-03 03:06:35 | Dunamale (Aththanagalu Oya) | 3.55 | 🟡 Alert | 0.050 | 🔺 Rising |
| 2026-12-03 03:27:16 | Panadugama (Nilwala Ganga) | 5.42 | 🟡 Alert | 0.010 | 🔺 Rising |
| 2026-12-03 01:41:00 | Magura (Kalu Ganga) | 4.37 | 🟡 Alert | -0.150 |  |
| 2026-12-03 01:04:25 | Urawa (Nilwala Ganga) | 1.68 | 🟢 Normal | 7.087 | 🔺 Rising |
| 2026-12-03 03:03:58 | Giriulla (Maha Oya) | 3.32 | 🟢 Normal | 0.321 | 🔺 Rising |
| 2026-12-03 03:06:16 | Badalgama (Maha Oya) | 3.22 | 🟢 Normal | 0.212 | 🔺 Rising |
| 2026-12-03 03:05:07 | Hanwella (Kelani Ganga) | 3.64 | 🟢 Normal | 0.086 | 🔺 Rising |
| 2026-12-03 03:04:54 | Thalgahagoda (Nilwala Ganga) | 1.23 | 🟢 Normal | 0.051 | 🔺 Rising |
| 2026-12-02 18:02:44 | Weraganthota (Mahaweli Ganga) | -1.90 | 🟢 Normal | 0.049 | 🔺 Rising |
| 2026-12-03 03:03:49 | Yaka Wewa (Ma Oya) | 3.15 | 🟢 Normal | 0.048 | 🔺 Rising |
| 2026-12-03 03:07:11 | Baddegama (Gin Ganga) | 2.64 | 🟢 Normal | 0.044 | 🔺 Rising |
| 2026-12-03 03:05:41 | Padiyathalawa (Maduru Oya) | 1.26 | 🟢 Normal | 0.037 | 🔺 Rising |
| 2026-12-03 03:04:44 | Manampitiya (Mahaweli Ganga) | 1.98 | 🟢 Normal | 0.033 | 🔺 Rising |
| 2026-12-03 02:01:40 | Kuda Oya (Kirindi Oya) | 1.59 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-03 03:06:30 | Kithulgala (Kelani Ganga) | 1.70 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-03 02:37:01 | Putupaula (Kalu Ganga) | 1.07 | 🟢 Normal | 0.008 | 🔺 Rising |
| 2026-12-03 03:01:05 | Moragaswewa (Deduru Oya) | 0.41 | 🟢 Normal | 0.000 |  |
| 2026-12-03 03:03:53 | Nawalapitiya (Mahaweli Ganga) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-12-02 18:09:41 | Galgamuwa (Mee Oya) | 0.29 | 🟢 Normal | 0.000 |  |
| 2026-12-03 03:05:27 | Nagalagam Street (Kelani Ganga) | 0.67 | 🟢 Normal | 0.000 |  |
| 2026-12-03 03:00:59 | Moraketiya (Walawe Ganga) | 2.40 | 🟢 Normal | 0.000 |  |
| 2026-12-03 03:03:27 | Thaldena (Mahaweli Ganga) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-03 03:01:11 | Katharagama (Menik Ganga) | 0.32 | 🟢 Normal | 0.000 |  |
| 2026-12-03 03:00:10 | Thawalama (Gin Ganga) | 2.75 | 🟢 Normal | 0.000 |  |
| 2026-12-03 02:06:57 | Thanamalwila (Kirindi Oya) | 1.22 | 🟢 Normal | 0.000 |  |
| 2026-12-03 03:04:20 | Siyambalanduwa (Heda Oya) | 0.72 | 🟢 Normal | -0.010 |  |
| 2026-12-03 03:02:36 | Nakkala (Kumbukkan Oya) | 0.98 | 🟢 Normal | -0.019 |  |
| 2026-12-03 03:01:27 | Wellawaya (Kirindi Oya) | 1.52 | 🟢 Normal | -0.020 |  |
| 2026-12-03 02:01:52 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.90 | 🟢 Normal | -0.022 |  |
| 2026-12-03 03:01:20 | Ellagawa (Kalu Ganga) | 6.05 | 🟢 Normal | -0.030 |  |
| 2026-12-02 18:09:59 | Thanthirimale (Malwathu Oya) | 1.50 | 🟢 Normal | -0.035 |  |
| 2026-12-03 03:07:35 | Holombuwa (Kelani Ganga) | 1.11 | 🟢 Normal | -0.045 |  |
| 2026-12-03 03:05:35 | Norwood (Kelani Ganga) | 0.94 | 🟢 Normal | -0.048 |  |
| 2026-12-03 03:06:33 | Peradeniya (Mahaweli Ganga) | 3.25 | 🟢 Normal | -0.066 |  |
| 2026-12-03 03:06:09 | Rathnapura (Kalu Ganga) | 2.67 | 🟢 Normal | -0.077 |  |
| 2026-12-03 03:03:18 | Deraniyagala (Kelani Ganga) | 0.78 | 🟢 Normal | -0.155 |  |
| 2026-12-03 03:02:37 | Glencourse (Kelani Ganga) | 11.64 | 🟢 Normal | -0.167 |  |
| 2026-12-03 03:00:35 | Horowpothana (Yan Oya) | 4.83 | 🟢 Normal | -0.269 |  |
| 2026-12-03 00:07:31 | Pitabeddara (Nilwala Ganga) | 2.95 | 🟢 Normal | -54.000 |  |

## River Water Level Charts by Station

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)