# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--25_20:28:08-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **352,447 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Manampitiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **36** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-25 20:28:08 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-25 20:18:41 | Thaldena (Mahaweli Ganga) | 1.20 | 🟢 Normal | 0.000 |  |
| 2026-12-25 20:16:53 | Thalgahagoda (Nilwala Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-25 20:11:52 | Rathnapura (Kalu Ganga) | 1.39 | 🟢 Normal | 0.237 | 🔺 Rising |
| 2026-12-25 20:10:50 | Panadugama (Nilwala Ganga) | 3.63 | 🟢 Normal | -0.009 |  |
| 2026-12-25 20:10:38 | Putupaula (Kalu Ganga) | 0.30 | 🟢 Normal | -0.150 |  |
| 2026-12-25 20:09:15 | Holombuwa (Kelani Ganga) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-12-25 20:08:19 | Nagalagam Street (Kelani Ganga) | 0.24 | 🟢 Normal | -0.030 |  |
| 2026-12-25 20:08:12 | Hanwella (Kelani Ganga) | 0.83 | 🟢 Normal | -0.010 |  |
| 2026-12-25 20:07:31 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.52 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-25 20:07:13 | Kithulgala (Kelani Ganga) | 1.62 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-25 20:07:03 | Nawalapitiya (Mahaweli Ganga) | 1.17 | 🟢 Normal | 0.000 |  |
| 2026-12-25 20:06:04 | Urawa (Nilwala Ganga) | 0.83 | 🟢 Normal | 0.024 | 🔺 Rising |
| 2026-12-25 20:05:29 | Badalgama (Maha Oya) | 2.38 | 🟢 Normal | 0.000 |  |
| 2026-12-25 20:05:19 | Padiyathalawa (Maduru Oya) | 2.60 | 🟢 Normal | -0.395 |  |
| 2026-12-25 20:04:57 | Katharagama (Menik Ganga) | 0.26 | 🟢 Normal | 0.000 |  |
| 2026-12-25 20:04:54 | Baddegama (Gin Ganga) | 1.80 | 🟢 Normal | -0.022 |  |
| 2026-12-25 20:04:31 | Dunamale (Aththanagalu Oya) | 0.89 | 🟢 Normal | 0.000 |  |
| 2026-12-25 20:03:59 | Peradeniya (Mahaweli Ganga) | 2.06 | 🟢 Normal | -0.021 |  |
| 2026-12-25 20:03:47 | Horowpothana (Yan Oya) | 2.25 | 🟢 Normal | 0.000 |  |
| 2026-12-25 20:03:36 | Magura (Kalu Ganga) | 2.17 | 🟢 Normal | 0.104 | 🔺 Rising |
| 2026-12-25 20:03:27 | Thawalama (Gin Ganga) | 1.84 | 🟢 Normal | 0.042 | 🔺 Rising |
| 2026-12-25 20:03:06 | Siyambalanduwa (Heda Oya) | 4.04 | 🟢 Normal | 0.217 | 🔺 Rising |
| 2026-12-25 20:02:53 | Pitabeddara (Nilwala Ganga) | 1.05 | 🟢 Normal | -0.023 |  |
| 2026-12-25 20:02:51 | Ellagawa (Kalu Ganga) | 4.73 | 🟢 Normal | -0.011 |  |
| 2026-12-25 20:02:42 | Deraniyagala (Kelani Ganga) | 0.45 | 🟢 Normal | -0.050 |  |
| 2026-12-25 20:02:42 | Norwood (Kelani Ganga) | 0.75 | 🟢 Normal | 0.000 |  |
| 2026-12-25 20:02:36 | Giriulla (Maha Oya) | 1.25 | 🟢 Normal | 0.000 |  |
| 2026-12-25 20:02:19 | Glencourse (Kelani Ganga) | 9.09 | 🟢 Normal | -0.031 |  |
| 2026-12-25 20:01:15 | Kuda Oya (Kirindi Oya) | 1.39 | 🟢 Normal | 0.000 |  |
| 2026-12-25 20:01:05 | Manampitiya (Mahaweli Ganga) | 3.70 | 🟡 Alert | 0.072 | 🔺 Rising |
| 2026-12-25 20:00:49 | Moragaswewa (Deduru Oya) | 1.27 | 🟢 Normal | 0.000 |  |
| 2026-12-25 20:00:41 | Thanamalwila (Kirindi Oya) | 1.42 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-25 20:00:24 | Moraketiya (Walawe Ganga) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-25 20:00:22 | Nakkala (Kumbukkan Oya) | 2.12 | 🟢 Normal | 0.440 | 🔺 Rising |
| 2026-12-25 20:00:17 | Wellawaya (Kirindi Oya) | 1.35 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-25 20:01:05 | Manampitiya (Mahaweli Ganga) | 3.70 | 🟡 Alert | 0.072 | 🔺 Rising |
| 2026-12-25 20:00:22 | Nakkala (Kumbukkan Oya) | 2.12 | 🟢 Normal | 0.440 | 🔺 Rising |
| 2026-12-25 20:11:52 | Rathnapura (Kalu Ganga) | 1.39 | 🟢 Normal | 0.237 | 🔺 Rising |
| 2026-12-25 20:03:06 | Siyambalanduwa (Heda Oya) | 4.04 | 🟢 Normal | 0.217 | 🔺 Rising |
| 2026-12-25 20:03:36 | Magura (Kalu Ganga) | 2.17 | 🟢 Normal | 0.104 | 🔺 Rising |
| 2026-12-25 18:05:02 | Weraganthota (Mahaweli Ganga) | 1.34 | 🟢 Normal | 0.056 | 🔺 Rising |
| 2026-12-25 20:03:27 | Thawalama (Gin Ganga) | 1.84 | 🟢 Normal | 0.042 | 🔺 Rising |
| 2026-12-25 20:06:04 | Urawa (Nilwala Ganga) | 0.83 | 🟢 Normal | 0.024 | 🔺 Rising |
| 2026-12-25 20:07:31 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.52 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-25 20:07:13 | Kithulgala (Kelani Ganga) | 1.62 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-25 20:00:41 | Thanamalwila (Kirindi Oya) | 1.42 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-25 20:00:17 | Wellawaya (Kirindi Oya) | 1.35 | 🟢 Normal | 0.000 |  |
| 2026-12-25 20:00:49 | Moragaswewa (Deduru Oya) | 1.27 | 🟢 Normal | 0.000 |  |
| 2026-12-25 20:07:03 | Nawalapitiya (Mahaweli Ganga) | 1.17 | 🟢 Normal | 0.000 |  |
| 2026-12-25 20:28:08 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-25 20:02:36 | Giriulla (Maha Oya) | 1.25 | 🟢 Normal | 0.000 |  |
| 2026-12-25 20:03:47 | Horowpothana (Yan Oya) | 2.25 | 🟢 Normal | 0.000 |  |
| 2026-12-25 18:05:12 | Galgamuwa (Mee Oya) | 0.27 | 🟢 Normal | 0.000 |  |
| 2026-12-25 20:02:42 | Norwood (Kelani Ganga) | 0.75 | 🟢 Normal | 0.000 |  |
| 2026-12-25 20:00:24 | Moraketiya (Walawe Ganga) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-25 20:04:31 | Dunamale (Aththanagalu Oya) | 0.89 | 🟢 Normal | 0.000 |  |
| 2026-12-25 20:18:41 | Thaldena (Mahaweli Ganga) | 1.20 | 🟢 Normal | 0.000 |  |
| 2026-12-25 20:04:57 | Katharagama (Menik Ganga) | 0.26 | 🟢 Normal | 0.000 |  |
| 2026-12-25 20:05:29 | Badalgama (Maha Oya) | 2.38 | 🟢 Normal | 0.000 |  |
| 2026-12-25 20:09:15 | Holombuwa (Kelani Ganga) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-12-25 18:00:48 | Thanthirimale (Malwathu Oya) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-25 20:16:53 | Thalgahagoda (Nilwala Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-25 20:01:15 | Kuda Oya (Kirindi Oya) | 1.39 | 🟢 Normal | 0.000 |  |
| 2026-12-25 20:10:50 | Panadugama (Nilwala Ganga) | 3.63 | 🟢 Normal | -0.009 |  |
| 2026-12-25 20:08:12 | Hanwella (Kelani Ganga) | 0.83 | 🟢 Normal | -0.010 |  |
| 2026-12-25 20:02:51 | Ellagawa (Kalu Ganga) | 4.73 | 🟢 Normal | -0.011 |  |
| 2026-12-25 20:03:59 | Peradeniya (Mahaweli Ganga) | 2.06 | 🟢 Normal | -0.021 |  |
| 2026-12-25 20:04:54 | Baddegama (Gin Ganga) | 1.80 | 🟢 Normal | -0.022 |  |
| 2026-12-25 20:02:53 | Pitabeddara (Nilwala Ganga) | 1.05 | 🟢 Normal | -0.023 |  |
| 2026-12-25 20:08:19 | Nagalagam Street (Kelani Ganga) | 0.24 | 🟢 Normal | -0.030 |  |
| 2026-12-25 20:02:19 | Glencourse (Kelani Ganga) | 9.09 | 🟢 Normal | -0.031 |  |
| 2026-12-25 20:02:42 | Deraniyagala (Kelani Ganga) | 0.45 | 🟢 Normal | -0.050 |  |
| 2026-12-25 20:10:38 | Putupaula (Kalu Ganga) | 0.30 | 🟢 Normal | -0.150 |  |
| 2026-12-25 20:05:19 | Padiyathalawa (Maduru Oya) | 2.60 | 🟢 Normal | -0.395 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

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

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)