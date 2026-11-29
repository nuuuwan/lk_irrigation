# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--11--29_16:12:47-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **329,010 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Panadugama — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **41** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-11-29 16:12:47 | Magura (Kalu Ganga) | 2.46 | 🟢 Normal | -0.038 |  |
| 2026-11-29 16:12:25 | Kuda Oya (Kirindi Oya) | 1.94 | 🟢 Normal | 0.000 |  |
| 2026-11-29 16:10:12 | Thalgahagoda (Nilwala Ganga) | 1.30 | 🟢 Normal | -0.011 |  |
| 2026-11-29 16:08:35 | Badalgama (Maha Oya) | 3.08 | 🟢 Normal | 0.000 |  |
| 2026-11-29 16:08:19 | Holombuwa (Kelani Ganga) | 0.95 | 🟢 Normal | -0.009 |  |
| 2026-11-29 16:06:55 | Glencourse (Kelani Ganga) | 10.26 | 🟢 Normal | -0.097 |  |
| 2026-11-29 16:06:23 | Siyambalanduwa (Heda Oya) | 0.68 | 🟢 Normal | 0.000 |  |
| 2026-11-29 16:06:05 | Galgamuwa (Mee Oya) | 0.24 | 🟢 Normal | -0.020 |  |
| 2026-11-29 16:06:04 | Baddegama (Gin Ganga) | 2.59 | 🟢 Normal | -0.010 |  |
| 2026-11-29 16:05:45 | Pitabeddara (Nilwala Ganga) | 2.30 | 🟢 Normal | 0.883 | 🔺 Rising |
| 2026-11-29 16:05:29 | Badalgama (Maha Oya) | 3.08 | 🟢 Normal | 0.000 |  |
| 2026-11-29 16:05:10 | Putupaula (Kalu Ganga) | 1.50 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-11-29 16:05:00 | Thawalama (Gin Ganga) | 1.91 | 🟢 Normal | -0.019 |  |
| 2026-11-29 16:04:56 | Peradeniya (Mahaweli Ganga) | 2.48 | 🟢 Normal | 0.000 |  |
| 2026-11-29 16:04:52 | Katharagama (Menik Ganga) | 0.36 | 🟢 Normal | 0.000 |  |
| 2026-11-29 16:04:45 | Thaldena (Mahaweli Ganga) | 0.54 | 🟢 Normal | -0.038 |  |
| 2026-11-29 16:04:37 | Urawa (Nilwala Ganga) | 2.39 | 🟢 Normal | 0.000 |  |
| 2026-11-29 16:04:35 | Horowpothana (Yan Oya) | 2.16 | 🟢 Normal | -0.009 |  |
| 2026-11-29 16:04:24 | Kithulgala (Kelani Ganga) | 1.47 | 🟢 Normal | -0.225 |  |
| 2026-11-29 16:03:51 | Ellagawa (Kalu Ganga) | 6.81 | 🟢 Normal | -0.077 |  |
| 2026-11-29 16:03:43 | Moragaswewa (Deduru Oya) | 1.18 | 🟢 Normal | 0.000 |  |
| 2026-11-29 16:03:40 | Yaka Wewa (Ma Oya) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-11-29 16:03:34 | Panadugama (Nilwala Ganga) | 5.03 | 🟡 Alert | -0.022 |  |
| 2026-11-29 16:03:26 | Urawa (Nilwala Ganga) | 2.39 | 🟢 Normal | 0.000 |  |
| 2026-11-29 16:03:26 | Nagalagam Street (Kelani Ganga) | 0.67 | 🟢 Normal | 0.066 | 🔺 Rising |
| 2026-11-29 16:03:19 | Hanwella (Kelani Ganga) | 2.52 | 🟢 Normal | -0.060 |  |
| 2026-11-29 16:02:59 | Dunamale (Aththanagalu Oya) | 2.88 | 🟢 Normal | -0.079 |  |
| 2026-11-29 16:02:54 | Manampitiya (Mahaweli Ganga) | 1.70 | 🟢 Normal | -0.050 |  |
| 2026-11-29 16:02:38 | Nakkala (Kumbukkan Oya) | 0.90 | 🟢 Normal | -0.010 |  |
| 2026-11-29 16:02:36 | Giriulla (Maha Oya) | 1.78 | 🟢 Normal | -0.020 |  |
| 2026-11-29 16:02:33 | Norwood (Kelani Ganga) | 0.87 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-11-29 16:02:24 | Rathnapura (Kalu Ganga) | 2.69 | 🟢 Normal | -0.117 |  |
| 2026-11-29 16:02:11 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.71 | 🟢 Normal | -0.040 |  |
| 2026-11-29 16:01:59 | Thanamalwila (Kirindi Oya) | 1.62 | 🟢 Normal | -0.030 |  |
| 2026-11-29 16:01:41 | Deraniyagala (Kelani Ganga) | 0.99 | 🟢 Normal | 0.131 | 🔺 Rising |
| 2026-11-29 16:01:39 | Nawalapitiya (Mahaweli Ganga) | 1.23 | 🟢 Normal | -0.010 |  |
| 2026-11-29 16:01:36 | Moraketiya (Walawe Ganga) | 1.76 | 🟢 Normal | -0.020 |  |
| 2026-11-29 16:01:34 | Thanthirimale (Malwathu Oya) | 1.33 | 🟢 Normal | -0.010 |  |
| 2026-11-29 16:01:06 | Padiyathalawa (Maduru Oya) | 0.51 | 🟢 Normal | 0.000 |  |
| 2026-11-29 16:00:54 | Weraganthota (Mahaweli Ganga) | -2.64 | 🟢 Normal | -0.140 |  |
| 2026-11-29 16:00:34 | Wellawaya (Kirindi Oya) | 1.26 | 🟢 Normal | -0.020 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-11-29 16:03:34 | Panadugama (Nilwala Ganga) | 5.03 | 🟡 Alert | -0.022 |  |
| 2026-11-29 16:05:45 | Pitabeddara (Nilwala Ganga) | 2.30 | 🟢 Normal | 0.883 | 🔺 Rising |
| 2026-11-29 16:01:41 | Deraniyagala (Kelani Ganga) | 0.99 | 🟢 Normal | 0.131 | 🔺 Rising |
| 2026-11-29 16:03:26 | Nagalagam Street (Kelani Ganga) | 0.67 | 🟢 Normal | 0.066 | 🔺 Rising |
| 2026-11-29 16:05:10 | Putupaula (Kalu Ganga) | 1.50 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-11-29 16:02:33 | Norwood (Kelani Ganga) | 0.87 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-11-29 16:03:43 | Moragaswewa (Deduru Oya) | 1.18 | 🟢 Normal | 0.000 |  |
| 2026-11-29 16:03:40 | Yaka Wewa (Ma Oya) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-11-29 16:01:06 | Padiyathalawa (Maduru Oya) | 0.51 | 🟢 Normal | 0.000 |  |
| 2026-11-29 16:06:23 | Siyambalanduwa (Heda Oya) | 0.68 | 🟢 Normal | 0.000 |  |
| 2026-11-29 16:04:52 | Katharagama (Menik Ganga) | 0.36 | 🟢 Normal | 0.000 |  |
| 2026-11-29 16:08:35 | Badalgama (Maha Oya) | 3.08 | 🟢 Normal | 0.000 |  |
| 2026-11-29 16:04:56 | Peradeniya (Mahaweli Ganga) | 2.48 | 🟢 Normal | 0.000 |  |
| 2026-11-29 16:04:37 | Urawa (Nilwala Ganga) | 2.39 | 🟢 Normal | 0.000 |  |
| 2026-11-29 16:12:25 | Kuda Oya (Kirindi Oya) | 1.94 | 🟢 Normal | 0.000 |  |
| 2026-11-29 16:08:19 | Holombuwa (Kelani Ganga) | 0.95 | 🟢 Normal | -0.009 |  |
| 2026-11-29 16:04:35 | Horowpothana (Yan Oya) | 2.16 | 🟢 Normal | -0.009 |  |
| 2026-11-29 16:02:38 | Nakkala (Kumbukkan Oya) | 0.90 | 🟢 Normal | -0.010 |  |
| 2026-11-29 16:01:39 | Nawalapitiya (Mahaweli Ganga) | 1.23 | 🟢 Normal | -0.010 |  |
| 2026-11-29 16:01:34 | Thanthirimale (Malwathu Oya) | 1.33 | 🟢 Normal | -0.010 |  |
| 2026-11-29 16:06:04 | Baddegama (Gin Ganga) | 2.59 | 🟢 Normal | -0.010 |  |
| 2026-11-29 16:10:12 | Thalgahagoda (Nilwala Ganga) | 1.30 | 🟢 Normal | -0.011 |  |
| 2026-11-29 16:05:00 | Thawalama (Gin Ganga) | 1.91 | 🟢 Normal | -0.019 |  |
| 2026-11-29 16:01:36 | Moraketiya (Walawe Ganga) | 1.76 | 🟢 Normal | -0.020 |  |
| 2026-11-29 16:00:34 | Wellawaya (Kirindi Oya) | 1.26 | 🟢 Normal | -0.020 |  |
| 2026-11-29 16:06:05 | Galgamuwa (Mee Oya) | 0.24 | 🟢 Normal | -0.020 |  |
| 2026-11-29 16:02:36 | Giriulla (Maha Oya) | 1.78 | 🟢 Normal | -0.020 |  |
| 2026-11-29 16:01:59 | Thanamalwila (Kirindi Oya) | 1.62 | 🟢 Normal | -0.030 |  |
| 2026-11-29 16:12:47 | Magura (Kalu Ganga) | 2.46 | 🟢 Normal | -0.038 |  |
| 2026-11-29 16:04:45 | Thaldena (Mahaweli Ganga) | 0.54 | 🟢 Normal | -0.038 |  |
| 2026-11-29 16:02:11 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.71 | 🟢 Normal | -0.040 |  |
| 2026-11-29 16:02:54 | Manampitiya (Mahaweli Ganga) | 1.70 | 🟢 Normal | -0.050 |  |
| 2026-11-29 16:03:19 | Hanwella (Kelani Ganga) | 2.52 | 🟢 Normal | -0.060 |  |
| 2026-11-29 16:03:51 | Ellagawa (Kalu Ganga) | 6.81 | 🟢 Normal | -0.077 |  |
| 2026-11-29 16:02:59 | Dunamale (Aththanagalu Oya) | 2.88 | 🟢 Normal | -0.079 |  |
| 2026-11-29 16:06:55 | Glencourse (Kelani Ganga) | 10.26 | 🟢 Normal | -0.097 |  |
| 2026-11-29 16:02:24 | Rathnapura (Kalu Ganga) | 2.69 | 🟢 Normal | -0.117 |  |
| 2026-11-29 16:00:54 | Weraganthota (Mahaweli Ganga) | -2.64 | 🟢 Normal | -0.140 |  |
| 2026-11-29 16:04:24 | Kithulgala (Kelani Ganga) | 1.47 | 🟢 Normal | -0.225 |  |

## River Water Level Charts by Station

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)