# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--01_21:21:23-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **330,985 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **39** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-01 21:21:23 | Panadugama (Nilwala Ganga) | 4.38 | 🟢 Normal | 0.000 |  |
| 2026-12-01 21:21:01 | Holombuwa (Kelani Ganga) | 0.68 | 🟢 Normal | 0.000 |  |
| 2026-12-01 21:13:08 | Thalgahagoda (Nilwala Ganga) | 1.19 | 🟢 Normal | 0.000 |  |
| 2026-12-01 21:10:59 | Panadugama (Nilwala Ganga) | 4.38 | 🟢 Normal | 0.000 |  |
| 2026-12-01 21:08:46 | Hanwella (Kelani Ganga) | 1.56 | 🟢 Normal | -0.010 |  |
| 2026-12-01 21:07:44 | Pitabeddara (Nilwala Ganga) | 1.28 | 🟢 Normal | 0.000 |  |
| 2026-12-01 21:07:35 | Urawa (Nilwala Ganga) | 1.26 | 🟢 Normal | 0.319 | 🔺 Rising |
| 2026-12-01 21:07:31 | Magura (Kalu Ganga) | 1.95 | 🟢 Normal | 0.000 |  |
| 2026-12-01 21:07:30 | Magura (Kalu Ganga) | 1.95 | 🟢 Normal | 0.000 |  |
| 2026-12-01 21:07:08 | Nawalapitiya (Mahaweli Ganga) | 1.19 | 🟢 Normal | 0.000 |  |
| 2026-12-01 21:06:45 | Baddegama (Gin Ganga) | 1.52 | 🟢 Normal | -0.019 |  |
| 2026-12-01 21:06:31 | Deraniyagala (Kelani Ganga) | 0.53 | 🟢 Normal | -0.019 |  |
| 2026-12-01 21:06:22 | Thalgahagoda (Nilwala Ganga) | 1.19 | 🟢 Normal | 0.000 |  |
| 2026-12-01 21:06:19 | Rathnapura (Kalu Ganga) | 1.57 | 🟢 Normal | -0.011 |  |
| 2026-12-01 21:06:07 | Nagalagam Street (Kelani Ganga) | 0.61 | 🟢 Normal | 0.000 |  |
| 2026-12-01 21:05:14 | Katharagama (Menik Ganga) | 0.53 | 🟢 Normal | 0.000 |  |
| 2026-12-01 21:05:09 | Norwood (Kelani Ganga) | 0.80 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-01 21:05:02 | Glencourse (Kelani Ganga) | 9.65 | 🟢 Normal | 0.048 | 🔺 Rising |
| 2026-12-01 21:04:00 | Nakkala (Kumbukkan Oya) | 0.93 | 🟢 Normal | 0.050 | 🔺 Rising |
| 2026-12-01 21:03:35 | Dunamale (Aththanagalu Oya) | 1.88 | 🟢 Normal | 0.000 |  |
| 2026-12-01 21:03:17 | Badalgama (Maha Oya) | 2.67 | 🟢 Normal | 0.000 |  |
| 2026-12-01 21:03:17 | Wellawaya (Kirindi Oya) | 1.14 | 🟢 Normal | -0.010 |  |
| 2026-12-01 21:02:53 | Giriulla (Maha Oya) | 1.37 | 🟢 Normal | -0.010 |  |
| 2026-12-01 21:02:29 | Thaldena (Mahaweli Ganga) | 0.40 | 🟢 Normal | -0.020 |  |
| 2026-12-01 21:02:25 | Kithulgala (Kelani Ganga) | 1.83 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-01 21:02:17 | Horowpothana (Yan Oya) | 1.91 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-01 21:02:14 | Kuda Oya (Kirindi Oya) | 1.51 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-01 21:02:11 | Padiyathalawa (Maduru Oya) | 0.39 | 🟢 Normal | -0.011 |  |
| 2026-12-01 21:02:11 | Ellagawa (Kalu Ganga) | 5.13 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-01 21:02:10 | Peradeniya (Mahaweli Ganga) | 2.46 | 🟢 Normal | 0.094 | 🔺 Rising |
| 2026-12-01 21:01:53 | Putupaula (Kalu Ganga) | 0.87 | 🟢 Normal | 0.023 | 🔺 Rising |
| 2026-12-01 21:01:46 | Thawalama (Gin Ganga) | 2.27 | 🟢 Normal | 0.319 | 🔺 Rising |
| 2026-12-01 21:01:40 | Thanamalwila (Kirindi Oya) | 1.27 | 🟢 Normal | -0.010 |  |
| 2026-12-01 21:01:38 | Moraketiya (Walawe Ganga) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-01 21:01:17 | Manampitiya (Mahaweli Ganga) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-01 21:01:15 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.26 | 🟢 Normal | -0.022 |  |
| 2026-12-01 21:01:08 | Moragaswewa (Deduru Oya) | 0.54 | 🟢 Normal | 0.000 |  |
| 2026-12-01 21:01:02 | Siyambalanduwa (Heda Oya) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-01 21:00:39 | Yaka Wewa (Ma Oya) | 0.50 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-01 21:07:35 | Urawa (Nilwala Ganga) | 1.26 | 🟢 Normal | 0.319 | 🔺 Rising |
| 2026-12-01 21:01:46 | Thawalama (Gin Ganga) | 2.27 | 🟢 Normal | 0.319 | 🔺 Rising |
| 2026-12-01 21:02:10 | Peradeniya (Mahaweli Ganga) | 2.46 | 🟢 Normal | 0.094 | 🔺 Rising |
| 2026-12-01 21:04:00 | Nakkala (Kumbukkan Oya) | 0.93 | 🟢 Normal | 0.050 | 🔺 Rising |
| 2026-12-01 21:05:02 | Glencourse (Kelani Ganga) | 9.65 | 🟢 Normal | 0.048 | 🔺 Rising |
| 2026-12-01 21:01:53 | Putupaula (Kalu Ganga) | 0.87 | 🟢 Normal | 0.023 | 🔺 Rising |
| 2026-12-01 21:02:11 | Ellagawa (Kalu Ganga) | 5.13 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-01 21:02:25 | Kithulgala (Kelani Ganga) | 1.83 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-01 21:02:17 | Horowpothana (Yan Oya) | 1.91 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-01 21:02:14 | Kuda Oya (Kirindi Oya) | 1.51 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-01 21:05:09 | Norwood (Kelani Ganga) | 0.80 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-01 18:03:05 | Weraganthota (Mahaweli Ganga) | -2.02 | 🟢 Normal | 0.000 |  |
| 2026-12-01 21:01:08 | Moragaswewa (Deduru Oya) | 0.54 | 🟢 Normal | 0.000 |  |
| 2026-12-01 21:07:08 | Nawalapitiya (Mahaweli Ganga) | 1.19 | 🟢 Normal | 0.000 |  |
| 2026-12-01 21:00:39 | Yaka Wewa (Ma Oya) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-12-01 18:02:18 | Galgamuwa (Mee Oya) | 0.14 | 🟢 Normal | 0.000 |  |
| 2026-12-01 21:07:31 | Magura (Kalu Ganga) | 1.95 | 🟢 Normal | 0.000 |  |
| 2026-12-01 21:07:44 | Pitabeddara (Nilwala Ganga) | 1.28 | 🟢 Normal | 0.000 |  |
| 2026-12-01 21:21:23 | Panadugama (Nilwala Ganga) | 4.38 | 🟢 Normal | 0.000 |  |
| 2026-12-01 21:06:07 | Nagalagam Street (Kelani Ganga) | 0.61 | 🟢 Normal | 0.000 |  |
| 2026-12-01 21:01:38 | Moraketiya (Walawe Ganga) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-01 21:01:02 | Siyambalanduwa (Heda Oya) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-01 21:03:35 | Dunamale (Aththanagalu Oya) | 1.88 | 🟢 Normal | 0.000 |  |
| 2026-12-01 21:05:14 | Katharagama (Menik Ganga) | 0.53 | 🟢 Normal | 0.000 |  |
| 2026-12-01 21:03:17 | Badalgama (Maha Oya) | 2.67 | 🟢 Normal | 0.000 |  |
| 2026-12-01 21:21:01 | Holombuwa (Kelani Ganga) | 0.68 | 🟢 Normal | 0.000 |  |
| 2026-12-01 21:01:17 | Manampitiya (Mahaweli Ganga) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-01 18:00:47 | Thanthirimale (Malwathu Oya) | 1.07 | 🟢 Normal | 0.000 |  |
| 2026-12-01 21:13:08 | Thalgahagoda (Nilwala Ganga) | 1.19 | 🟢 Normal | 0.000 |  |
| 2026-12-01 21:08:46 | Hanwella (Kelani Ganga) | 1.56 | 🟢 Normal | -0.010 |  |
| 2026-12-01 21:02:53 | Giriulla (Maha Oya) | 1.37 | 🟢 Normal | -0.010 |  |
| 2026-12-01 21:01:40 | Thanamalwila (Kirindi Oya) | 1.27 | 🟢 Normal | -0.010 |  |
| 2026-12-01 21:03:17 | Wellawaya (Kirindi Oya) | 1.14 | 🟢 Normal | -0.010 |  |
| 2026-12-01 21:06:19 | Rathnapura (Kalu Ganga) | 1.57 | 🟢 Normal | -0.011 |  |
| 2026-12-01 21:02:11 | Padiyathalawa (Maduru Oya) | 0.39 | 🟢 Normal | -0.011 |  |
| 2026-12-01 21:06:45 | Baddegama (Gin Ganga) | 1.52 | 🟢 Normal | -0.019 |  |
| 2026-12-01 21:06:31 | Deraniyagala (Kelani Ganga) | 0.53 | 🟢 Normal | -0.019 |  |
| 2026-12-01 21:02:29 | Thaldena (Mahaweli Ganga) | 0.40 | 🟢 Normal | -0.020 |  |
| 2026-12-01 21:01:15 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.26 | 🟢 Normal | -0.022 |  |

## River Water Level Charts by Station

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)