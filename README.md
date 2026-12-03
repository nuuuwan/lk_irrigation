# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--03_14:08:50-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **332,504 measurements** from **39** stations.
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
| 2026-12-03 14:08:50 | Thawalama (Gin Ganga) | 1.89 | 🟢 Normal | 0.114 | 🔺 Rising |
| 2026-12-03 14:08:46 | Baddegama (Gin Ganga) | 2.57 | 🟢 Normal | -0.018 |  |
| 2026-12-03 14:07:59 | Kithulgala (Kelani Ganga) | 1.80 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-03 14:07:13 | Magura (Kalu Ganga) | 2.79 | 🟢 Normal | -0.117 |  |
| 2026-12-03 14:06:48 | Thalgahagoda (Nilwala Ganga) | 1.38 | 🟢 Normal | 0.000 |  |
| 2026-12-03 14:06:39 | Nagalagam Street (Kelani Ganga) | 0.46 | 🟢 Normal | -0.056 |  |
| 2026-12-03 14:06:20 | Horowpothana (Yan Oya) | 4.62 | 🟢 Normal | -0.020 |  |
| 2026-12-03 14:05:59 | Peradeniya (Mahaweli Ganga) | 2.40 | 🟢 Normal | 0.000 |  |
| 2026-12-03 14:05:31 | Moragaswewa (Deduru Oya) | 0.45 | 🟢 Normal | 0.000 |  |
| 2026-12-03 14:05:30 | Galgamuwa (Mee Oya) | 0.40 | 🟢 Normal | 0.000 |  |
| 2026-12-03 14:05:07 | Holombuwa (Kelani Ganga) | 0.84 | 🟢 Normal | -0.010 |  |
| 2026-12-03 14:04:54 | Badalgama (Maha Oya) | 3.57 | 🟢 Normal | -0.061 |  |
| 2026-12-03 14:04:43 | Urawa (Nilwala Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-03 14:04:29 | Glencourse (Kelani Ganga) | 10.26 | 🟢 Normal | -0.057 |  |
| 2026-12-03 14:04:10 | Ellagawa (Kalu Ganga) | 5.78 | 🟢 Normal | -0.060 |  |
| 2026-12-03 14:03:58 | Weraganthota (Mahaweli Ganga) | -1.78 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-03 14:03:27 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.73 | 🟢 Normal | -0.050 |  |
| 2026-12-03 14:03:26 | Dunamale (Aththanagalu Oya) | 3.20 | 🟢 Normal | -0.088 |  |
| 2026-12-03 14:03:22 | Thaldena (Mahaweli Ganga) | 0.47 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-03 14:03:12 | Kuda Oya (Kirindi Oya) | 1.67 | 🟢 Normal | -0.010 |  |
| 2026-12-03 14:03:06 | Wellawaya (Kirindi Oya) | 1.27 | 🟢 Normal | -0.029 |  |
| 2026-12-03 14:02:50 | Manampitiya (Mahaweli Ganga) | 2.03 | 🟢 Normal | -0.010 |  |
| 2026-12-03 14:02:49 | Yaka Wewa (Ma Oya) | 1.00 | 🟢 Normal | -0.021 |  |
| 2026-12-03 14:02:49 | Deraniyagala (Kelani Ganga) | 0.61 | 🟢 Normal | 0.000 |  |
| 2026-12-03 14:02:45 | Padiyathalawa (Maduru Oya) | 1.15 | 🟢 Normal | 0.048 | 🔺 Rising |
| 2026-12-03 14:02:42 | Norwood (Kelani Ganga) | 0.84 | 🟢 Normal | 0.000 |  |
| 2026-12-03 14:02:38 | Hanwella (Kelani Ganga) | 2.66 | 🟢 Normal | -0.090 |  |
| 2026-12-03 14:02:34 | Siyambalanduwa (Heda Oya) | 0.68 | 🟢 Normal | 0.000 |  |
| 2026-12-03 14:02:17 | Moraketiya (Walawe Ganga) | 1.40 | 🟢 Normal | -0.308 |  |
| 2026-12-03 14:02:07 | Katharagama (Menik Ganga) | 0.32 | 🟢 Normal | 0.000 |  |
| 2026-12-03 14:02:06 | Rathnapura (Kalu Ganga) | 1.85 | 🟢 Normal | -0.071 |  |
| 2026-12-03 14:02:06 | Moragaswewa (Deduru Oya) | 0.45 | 🟢 Normal | 0.000 |  |
| 2026-12-03 14:02:03 | Giriulla (Maha Oya) | 2.33 | 🟢 Normal | -0.050 |  |
| 2026-12-03 14:01:51 | Thanamalwila (Kirindi Oya) | 1.46 | 🟢 Normal | -0.011 |  |
| 2026-12-03 14:01:38 | Nawalapitiya (Mahaweli Ganga) | 1.20 | 🟢 Normal | -0.010 |  |
| 2026-12-03 14:01:28 | Putupaula (Kalu Ganga) | 1.15 | 🟢 Normal | -0.031 |  |
| 2026-12-03 14:01:19 | Pitabeddara (Nilwala Ganga) | 1.54 | 🟢 Normal | 0.000 |  |
| 2026-12-03 14:00:45 | Nakkala (Kumbukkan Oya) | 0.88 | 🟢 Normal | -0.010 |  |
| 2026-12-03 14:00:13 | Thanthirimale (Malwathu Oya) | 2.36 | 🟢 Normal | -0.011 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-03 14:08:50 | Thawalama (Gin Ganga) | 1.89 | 🟢 Normal | 0.114 | 🔺 Rising |
| 2026-12-03 14:02:45 | Padiyathalawa (Maduru Oya) | 1.15 | 🟢 Normal | 0.048 | 🔺 Rising |
| 2026-12-03 14:07:59 | Kithulgala (Kelani Ganga) | 1.80 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-03 14:03:58 | Weraganthota (Mahaweli Ganga) | -1.78 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-03 14:03:22 | Thaldena (Mahaweli Ganga) | 0.47 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-03 14:05:31 | Moragaswewa (Deduru Oya) | 0.45 | 🟢 Normal | 0.000 |  |
| 2026-12-03 14:05:30 | Galgamuwa (Mee Oya) | 0.40 | 🟢 Normal | 0.000 |  |
| 2026-12-03 14:01:19 | Pitabeddara (Nilwala Ganga) | 1.54 | 🟢 Normal | 0.000 |  |
| 2026-12-03 14:02:42 | Norwood (Kelani Ganga) | 0.84 | 🟢 Normal | 0.000 |  |
| 2026-12-03 14:02:49 | Deraniyagala (Kelani Ganga) | 0.61 | 🟢 Normal | 0.000 |  |
| 2026-12-03 14:02:34 | Siyambalanduwa (Heda Oya) | 0.68 | 🟢 Normal | 0.000 |  |
| 2026-12-03 14:02:07 | Katharagama (Menik Ganga) | 0.32 | 🟢 Normal | 0.000 |  |
| 2026-12-03 14:05:59 | Peradeniya (Mahaweli Ganga) | 2.40 | 🟢 Normal | 0.000 |  |
| 2026-12-03 14:04:43 | Urawa (Nilwala Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-03 14:06:48 | Thalgahagoda (Nilwala Ganga) | 1.38 | 🟢 Normal | 0.000 |  |
| 2026-12-03 14:05:07 | Holombuwa (Kelani Ganga) | 0.84 | 🟢 Normal | -0.010 |  |
| 2026-12-03 14:03:12 | Kuda Oya (Kirindi Oya) | 1.67 | 🟢 Normal | -0.010 |  |
| 2026-12-03 14:01:38 | Nawalapitiya (Mahaweli Ganga) | 1.20 | 🟢 Normal | -0.010 |  |
| 2026-12-03 14:00:45 | Nakkala (Kumbukkan Oya) | 0.88 | 🟢 Normal | -0.010 |  |
| 2026-12-03 14:02:50 | Manampitiya (Mahaweli Ganga) | 2.03 | 🟢 Normal | -0.010 |  |
| 2026-12-03 14:01:51 | Thanamalwila (Kirindi Oya) | 1.46 | 🟢 Normal | -0.011 |  |
| 2026-12-03 14:00:13 | Thanthirimale (Malwathu Oya) | 2.36 | 🟢 Normal | -0.011 |  |
| 2026-12-03 14:08:46 | Baddegama (Gin Ganga) | 2.57 | 🟢 Normal | -0.018 |  |
| 2026-12-03 14:06:20 | Horowpothana (Yan Oya) | 4.62 | 🟢 Normal | -0.020 |  |
| 2026-12-03 14:02:49 | Yaka Wewa (Ma Oya) | 1.00 | 🟢 Normal | -0.021 |  |
| 2026-12-03 14:03:06 | Wellawaya (Kirindi Oya) | 1.27 | 🟢 Normal | -0.029 |  |
| 2026-12-03 14:01:28 | Putupaula (Kalu Ganga) | 1.15 | 🟢 Normal | -0.031 |  |
| 2026-12-03 13:02:25 | Panadugama (Nilwala Ganga) | 4.98 | 🟢 Normal | -0.033 |  |
| 2026-12-03 14:03:27 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.73 | 🟢 Normal | -0.050 |  |
| 2026-12-03 14:02:03 | Giriulla (Maha Oya) | 2.33 | 🟢 Normal | -0.050 |  |
| 2026-12-03 14:06:39 | Nagalagam Street (Kelani Ganga) | 0.46 | 🟢 Normal | -0.056 |  |
| 2026-12-03 14:04:29 | Glencourse (Kelani Ganga) | 10.26 | 🟢 Normal | -0.057 |  |
| 2026-12-03 14:04:10 | Ellagawa (Kalu Ganga) | 5.78 | 🟢 Normal | -0.060 |  |
| 2026-12-03 14:04:54 | Badalgama (Maha Oya) | 3.57 | 🟢 Normal | -0.061 |  |
| 2026-12-03 14:02:06 | Rathnapura (Kalu Ganga) | 1.85 | 🟢 Normal | -0.071 |  |
| 2026-12-03 14:03:26 | Dunamale (Aththanagalu Oya) | 3.20 | 🟢 Normal | -0.088 |  |
| 2026-12-03 14:02:38 | Hanwella (Kelani Ganga) | 2.66 | 🟢 Normal | -0.090 |  |
| 2026-12-03 14:07:13 | Magura (Kalu Ganga) | 2.79 | 🟢 Normal | -0.117 |  |
| 2026-12-03 14:02:17 | Moraketiya (Walawe Ganga) | 1.40 | 🟢 Normal | -0.308 |  |

## River Water Level Charts by Station

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)