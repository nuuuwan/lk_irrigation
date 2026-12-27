# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--27_07:03:30-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **353,719 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Manampitiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **17** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-27 07:03:30 | Thanamalwila (Kirindi Oya) | 1.34 | 🟢 Normal | 0.000 |  |
| 2026-12-27 07:03:26 | Deraniyagala (Kelani Ganga) | 0.49 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-27 07:03:24 | Hanwella (Kelani Ganga) | 0.80 | 🟢 Normal | 0.048 | 🔺 Rising |
| 2026-12-27 07:03:23 | Kithulgala (Kelani Ganga) | 1.56 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-27 07:02:57 | Wellawaya (Kirindi Oya) | 1.33 | 🟢 Normal | -0.010 |  |
| 2026-12-27 07:02:36 | Thaldena (Mahaweli Ganga) | 0.90 | 🟢 Normal | 0.000 |  |
| 2026-12-27 07:02:35 | Rathnapura (Kalu Ganga) | 1.88 | 🟢 Normal | -0.049 |  |
| 2026-12-27 07:02:33 | Siyambalanduwa (Heda Oya) | 1.45 | 🟢 Normal | -0.011 |  |
| 2026-12-27 07:02:08 | Baddegama (Gin Ganga) | 1.79 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-27 07:02:01 | Moragaswewa (Deduru Oya) | 1.14 | 🟢 Normal | -0.021 |  |
| 2026-12-27 07:01:58 | Nakkala (Kumbukkan Oya) | 1.47 | 🟢 Normal | -0.010 |  |
| 2026-12-27 07:01:20 | Galgamuwa (Mee Oya) | 0.25 | 🟢 Normal | 0.000 |  |
| 2026-12-27 07:00:47 | Ellagawa (Kalu Ganga) | 5.15 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-27 07:00:42 | Nawalapitiya (Mahaweli Ganga) | 1.03 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-27 07:00:32 | Thanthirimale (Malwathu Oya) | 1.25 | 🟢 Normal | 0.005 | 🔺 Rising |
| 2026-12-27 07:00:15 | Manampitiya (Mahaweli Ganga) | 3.09 | 🟡 Alert | 0.000 |  |
| 2026-12-27 06:29:42 | Galgamuwa (Mee Oya) | 0.25 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-27 07:00:15 | Manampitiya (Mahaweli Ganga) | 3.09 | 🟡 Alert | 0.000 |  |
| 2026-12-27 06:14:13 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.76 | 🟢 Normal | 0.857 | 🔺 Rising |
| 2026-12-27 06:02:39 | Glencourse (Kelani Ganga) | 9.27 | 🟢 Normal | 0.434 | 🔺 Rising |
| 2026-12-27 06:02:44 | Dunamale (Aththanagalu Oya) | 1.30 | 🟢 Normal | 0.180 | 🔺 Rising |
| 2026-12-27 06:01:35 | Putupaula (Kalu Ganga) | 0.81 | 🟢 Normal | 0.089 | 🔺 Rising |
| 2026-12-27 07:03:24 | Hanwella (Kelani Ganga) | 0.80 | 🟢 Normal | 0.048 | 🔺 Rising |
| 2026-12-27 07:03:26 | Deraniyagala (Kelani Ganga) | 0.49 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-27 06:00:38 | Magura (Kalu Ganga) | 1.90 | 🟢 Normal | 0.033 | 🔺 Rising |
| 2026-12-27 06:02:01 | Moraketiya (Walawe Ganga) | 1.72 | 🟢 Normal | 0.023 | 🔺 Rising |
| 2026-12-27 07:03:23 | Kithulgala (Kelani Ganga) | 1.56 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-27 07:00:42 | Nawalapitiya (Mahaweli Ganga) | 1.03 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-27 07:02:08 | Baddegama (Gin Ganga) | 1.79 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-27 07:00:47 | Ellagawa (Kalu Ganga) | 5.15 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-27 06:03:41 | Urawa (Nilwala Ganga) | 0.77 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-27 07:00:32 | Thanthirimale (Malwathu Oya) | 1.25 | 🟢 Normal | 0.005 | 🔺 Rising |
| 2026-12-27 06:02:44 | Yaka Wewa (Ma Oya) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-27 06:01:08 | Giriulla (Maha Oya) | 1.20 | 🟢 Normal | 0.000 |  |
| 2026-12-27 06:02:14 | Horowpothana (Yan Oya) | 2.17 | 🟢 Normal | 0.000 |  |
| 2026-12-27 07:01:20 | Galgamuwa (Mee Oya) | 0.25 | 🟢 Normal | 0.000 |  |
| 2026-12-27 06:08:54 | Pitabeddara (Nilwala Ganga) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-27 06:05:21 | Norwood (Kelani Ganga) | 0.68 | 🟢 Normal | 0.000 |  |
| 2026-12-27 06:05:30 | Padiyathalawa (Maduru Oya) | 1.35 | 🟢 Normal | 0.000 |  |
| 2026-12-27 06:10:13 | Nagalagam Street (Kelani Ganga) | 0.40 | 🟢 Normal | 0.000 |  |
| 2026-12-27 07:02:36 | Thaldena (Mahaweli Ganga) | 0.90 | 🟢 Normal | 0.000 |  |
| 2026-12-27 06:00:51 | Holombuwa (Kelani Ganga) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-12-27 06:02:05 | Kuda Oya (Kirindi Oya) | 1.43 | 🟢 Normal | 0.000 |  |
| 2026-12-27 07:03:30 | Thanamalwila (Kirindi Oya) | 1.34 | 🟢 Normal | 0.000 |  |
| 2026-12-27 06:09:15 | Thalgahagoda (Nilwala Ganga) | 0.77 | 🟢 Normal | -0.009 |  |
| 2026-12-27 07:02:57 | Wellawaya (Kirindi Oya) | 1.33 | 🟢 Normal | -0.010 |  |
| 2026-12-27 06:08:08 | Katharagama (Menik Ganga) | 0.25 | 🟢 Normal | -0.010 |  |
| 2026-12-27 06:05:34 | Badalgama (Maha Oya) | 2.38 | 🟢 Normal | -0.010 |  |
| 2026-12-27 07:01:58 | Nakkala (Kumbukkan Oya) | 1.47 | 🟢 Normal | -0.010 |  |
| 2026-12-27 07:02:33 | Siyambalanduwa (Heda Oya) | 1.45 | 🟢 Normal | -0.011 |  |
| 2026-12-27 06:04:51 | Weraganthota (Mahaweli Ganga) | -0.85 | 🟢 Normal | -0.017 |  |
| 2026-12-27 05:01:46 | Peradeniya (Mahaweli Ganga) | 2.04 | 🟢 Normal | -0.020 |  |
| 2026-12-27 07:02:01 | Moragaswewa (Deduru Oya) | 1.14 | 🟢 Normal | -0.021 |  |
| 2026-12-27 07:02:35 | Rathnapura (Kalu Ganga) | 1.88 | 🟢 Normal | -0.049 |  |
| 2026-12-27 06:07:54 | Panadugama (Nilwala Ganga) | 3.76 | 🟢 Normal | -0.092 |  |
| 2026-12-27 06:03:49 | Thawalama (Gin Ganga) | 1.84 | 🟢 Normal | -0.100 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)