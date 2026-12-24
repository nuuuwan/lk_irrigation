# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--24_18:16:06-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **351,490 measurements** from **39** stations.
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
| 2026-12-24 18:16:06 | Moragaswewa (Deduru Oya) | 0.48 | 🟢 Normal | 0.000 |  |
| 2026-12-24 18:11:27 | Urawa (Nilwala Ganga) | 0.83 | 🟢 Normal | 0.053 | 🔺 Rising |
| 2026-12-24 18:10:34 | Galgamuwa (Mee Oya) | 0.40 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-24 18:08:19 | Norwood (Kelani Ganga) | 0.70 | 🟢 Normal | 0.000 |  |
| 2026-12-24 18:07:55 | Kithulgala (Kelani Ganga) | 1.67 | 🟢 Normal | 0.229 | 🔺 Rising |
| 2026-12-24 18:06:50 | Pitabeddara (Nilwala Ganga) | 1.18 | 🟢 Normal | 0.085 | 🔺 Rising |
| 2026-12-24 18:06:47 | Holombuwa (Kelani Ganga) | 0.49 | 🟢 Normal | 0.000 |  |
| 2026-12-24 18:06:39 | Panadugama (Nilwala Ganga) | 3.45 | 🟢 Normal | -0.038 |  |
| 2026-12-24 18:06:20 | Badalgama (Maha Oya) | 2.34 | 🟢 Normal | 0.000 |  |
| 2026-12-24 18:06:07 | Dunamale (Aththanagalu Oya) | 0.93 | 🟢 Normal | -0.011 |  |
| 2026-12-24 18:06:00 | Thaldena (Mahaweli Ganga) | 0.79 | 🟢 Normal | -0.029 |  |
| 2026-12-24 18:06:00 | Thawalama (Gin Ganga) | 1.63 | 🟢 Normal | -0.011 |  |
| 2026-12-24 18:05:49 | Magura (Kalu Ganga) | 1.76 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-24 18:05:24 | Thanamalwila (Kirindi Oya) | 1.28 | 🟢 Normal | 0.000 |  |
| 2026-12-24 18:05:04 | Katharagama (Menik Ganga) | 0.40 | 🟢 Normal | -0.039 |  |
| 2026-12-24 18:04:36 | Thalgahagoda (Nilwala Ganga) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-24 18:04:08 | Horowpothana (Yan Oya) | 2.22 | 🟢 Normal | 0.000 |  |
| 2026-12-24 18:03:29 | Rathnapura (Kalu Ganga) | 1.08 | 🟢 Normal | 0.000 |  |
| 2026-12-24 18:03:07 | Glencourse (Kelani Ganga) | 9.09 | 🟢 Normal | -0.060 |  |
| 2026-12-24 18:02:56 | Ellagawa (Kalu Ganga) | 4.64 | 🟢 Normal | -0.020 |  |
| 2026-12-24 18:02:47 | Deraniyagala (Kelani Ganga) | 0.42 | 🟢 Normal | 0.000 |  |
| 2026-12-24 18:02:41 | Siyambalanduwa (Heda Oya) | 0.79 | 🟢 Normal | -0.010 |  |
| 2026-12-24 18:02:36 | Wellawaya (Kirindi Oya) | 1.27 | 🟢 Normal | 0.000 |  |
| 2026-12-24 18:02:31 | Giriulla (Maha Oya) | 1.21 | 🟢 Normal | 0.000 |  |
| 2026-12-24 18:02:30 | Manampitiya (Mahaweli Ganga) | 2.20 | 🟢 Normal | 0.247 | 🔺 Rising |
| 2026-12-24 18:02:25 | Hanwella (Kelani Ganga) | 0.85 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-24 18:02:13 | Peradeniya (Mahaweli Ganga) | 2.02 | 🟢 Normal | 0.022 | 🔺 Rising |
| 2026-12-24 18:02:09 | Thanthirimale (Malwathu Oya) | 1.15 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-24 18:02:02 | Nagalagam Street (Kelani Ganga) | 0.27 | 🟢 Normal | -0.062 |  |
| 2026-12-24 18:01:58 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | -0.010 |  |
| 2026-12-24 18:01:43 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-24 18:01:40 | Nawalapitiya (Mahaweli Ganga) | 1.02 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-24 18:01:38 | Kuda Oya (Kirindi Oya) | 1.41 | 🟢 Normal | 0.000 |  |
| 2026-12-24 18:01:07 | Padiyathalawa (Maduru Oya) | 1.80 | 🟢 Normal | -0.121 |  |
| 2026-12-24 18:00:49 | Nakkala (Kumbukkan Oya) | 1.30 | 🟢 Normal | -0.079 |  |
| 2026-12-24 18:00:41 | Putupaula (Kalu Ganga) | 0.51 | 🟢 Normal | -0.103 |  |
| 2026-12-24 18:00:39 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.58 | 🟢 Normal | -0.120 |  |
| 2026-12-24 18:00:21 | Baddegama (Gin Ganga) | 1.69 | 🟢 Normal | 0.012 | 🔺 Rising |
| 2026-12-24 18:00:14 | Weraganthota (Mahaweli Ganga) | -1.27 | 🟢 Normal | 0.012 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-24 18:02:30 | Manampitiya (Mahaweli Ganga) | 2.20 | 🟢 Normal | 0.247 | 🔺 Rising |
| 2026-12-24 18:07:55 | Kithulgala (Kelani Ganga) | 1.67 | 🟢 Normal | 0.229 | 🔺 Rising |
| 2026-12-24 18:06:50 | Pitabeddara (Nilwala Ganga) | 1.18 | 🟢 Normal | 0.085 | 🔺 Rising |
| 2026-12-24 18:11:27 | Urawa (Nilwala Ganga) | 0.83 | 🟢 Normal | 0.053 | 🔺 Rising |
| 2026-12-24 18:02:13 | Peradeniya (Mahaweli Ganga) | 2.02 | 🟢 Normal | 0.022 | 🔺 Rising |
| 2026-12-24 18:02:09 | Thanthirimale (Malwathu Oya) | 1.15 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-24 18:05:49 | Magura (Kalu Ganga) | 1.76 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-24 18:00:21 | Baddegama (Gin Ganga) | 1.69 | 🟢 Normal | 0.012 | 🔺 Rising |
| 2026-12-24 18:00:14 | Weraganthota (Mahaweli Ganga) | -1.27 | 🟢 Normal | 0.012 | 🔺 Rising |
| 2026-12-24 18:02:25 | Hanwella (Kelani Ganga) | 0.85 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-24 18:01:40 | Nawalapitiya (Mahaweli Ganga) | 1.02 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-24 18:10:34 | Galgamuwa (Mee Oya) | 0.40 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-24 18:02:36 | Wellawaya (Kirindi Oya) | 1.27 | 🟢 Normal | 0.000 |  |
| 2026-12-24 18:16:06 | Moragaswewa (Deduru Oya) | 0.48 | 🟢 Normal | 0.000 |  |
| 2026-12-24 18:01:43 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-24 18:02:31 | Giriulla (Maha Oya) | 1.21 | 🟢 Normal | 0.000 |  |
| 2026-12-24 18:04:08 | Horowpothana (Yan Oya) | 2.22 | 🟢 Normal | 0.000 |  |
| 2026-12-24 18:08:19 | Norwood (Kelani Ganga) | 0.70 | 🟢 Normal | 0.000 |  |
| 2026-12-24 18:02:47 | Deraniyagala (Kelani Ganga) | 0.42 | 🟢 Normal | 0.000 |  |
| 2026-12-24 18:06:20 | Badalgama (Maha Oya) | 2.34 | 🟢 Normal | 0.000 |  |
| 2026-12-24 18:06:47 | Holombuwa (Kelani Ganga) | 0.49 | 🟢 Normal | 0.000 |  |
| 2026-12-24 18:03:29 | Rathnapura (Kalu Ganga) | 1.08 | 🟢 Normal | 0.000 |  |
| 2026-12-24 18:04:36 | Thalgahagoda (Nilwala Ganga) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-24 18:01:38 | Kuda Oya (Kirindi Oya) | 1.41 | 🟢 Normal | 0.000 |  |
| 2026-12-24 18:05:24 | Thanamalwila (Kirindi Oya) | 1.28 | 🟢 Normal | 0.000 |  |
| 2026-12-24 18:02:41 | Siyambalanduwa (Heda Oya) | 0.79 | 🟢 Normal | -0.010 |  |
| 2026-12-24 18:01:58 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | -0.010 |  |
| 2026-12-24 18:06:07 | Dunamale (Aththanagalu Oya) | 0.93 | 🟢 Normal | -0.011 |  |
| 2026-12-24 18:06:00 | Thawalama (Gin Ganga) | 1.63 | 🟢 Normal | -0.011 |  |
| 2026-12-24 18:02:56 | Ellagawa (Kalu Ganga) | 4.64 | 🟢 Normal | -0.020 |  |
| 2026-12-24 18:06:00 | Thaldena (Mahaweli Ganga) | 0.79 | 🟢 Normal | -0.029 |  |
| 2026-12-24 18:06:39 | Panadugama (Nilwala Ganga) | 3.45 | 🟢 Normal | -0.038 |  |
| 2026-12-24 18:05:04 | Katharagama (Menik Ganga) | 0.40 | 🟢 Normal | -0.039 |  |
| 2026-12-24 18:03:07 | Glencourse (Kelani Ganga) | 9.09 | 🟢 Normal | -0.060 |  |
| 2026-12-24 18:02:02 | Nagalagam Street (Kelani Ganga) | 0.27 | 🟢 Normal | -0.062 |  |
| 2026-12-24 18:00:49 | Nakkala (Kumbukkan Oya) | 1.30 | 🟢 Normal | -0.079 |  |
| 2026-12-24 18:00:41 | Putupaula (Kalu Ganga) | 0.51 | 🟢 Normal | -0.103 |  |
| 2026-12-24 18:00:39 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.58 | 🟢 Normal | -0.120 |  |
| 2026-12-24 18:01:07 | Padiyathalawa (Maduru Oya) | 1.80 | 🟢 Normal | -0.121 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)