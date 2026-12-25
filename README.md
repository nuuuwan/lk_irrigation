# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--25_21:08:29-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **352,483 measurements** from **39** stations.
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
| 2026-12-25 21:08:29 | Padiyathalawa (Maduru Oya) | 2.50 | 🟢 Normal | -0.095 |  |
| 2026-12-25 21:08:26 | Pitabeddara (Nilwala Ganga) | 1.05 | 🟢 Normal | 0.000 |  |
| 2026-12-25 21:08:13 | Ellagawa (Kalu Ganga) | 4.72 | 🟢 Normal | -0.009 |  |
| 2026-12-25 21:08:02 | Baddegama (Gin Ganga) | 1.80 | 🟢 Normal | 0.000 |  |
| 2026-12-25 21:07:43 | Norwood (Kelani Ganga) | 0.74 | 🟢 Normal | -0.009 |  |
| 2026-12-25 21:06:53 | Siyambalanduwa (Heda Oya) | 3.89 | 🟢 Normal | -0.141 |  |
| 2026-12-25 21:06:49 | Rathnapura (Kalu Ganga) | 1.77 | 🟢 Normal | 0.415 | 🔺 Rising |
| 2026-12-25 21:06:42 | Badalgama (Maha Oya) | 2.37 | 🟢 Normal | -0.010 |  |
| 2026-12-25 21:05:58 | Kithulgala (Kelani Ganga) | 1.61 | 🟢 Normal | -0.010 |  |
| 2026-12-25 21:05:51 | Nagalagam Street (Kelani Ganga) | 0.21 | 🟢 Normal | -0.032 |  |
| 2026-12-25 21:05:35 | Thanamalwila (Kirindi Oya) | 1.42 | 🟢 Normal | 0.000 |  |
| 2026-12-25 21:04:52 | Holombuwa (Kelani Ganga) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-12-25 21:04:47 | Katharagama (Menik Ganga) | 0.26 | 🟢 Normal | 0.000 |  |
| 2026-12-25 21:04:46 | Thalgahagoda (Nilwala Ganga) | 0.96 | 🟢 Normal | -0.050 |  |
| 2026-12-25 21:03:32 | Horowpothana (Yan Oya) | 2.25 | 🟢 Normal | 0.000 |  |
| 2026-12-25 21:03:23 | Hanwella (Kelani Ganga) | 0.82 | 🟢 Normal | -0.011 |  |
| 2026-12-25 21:03:21 | Urawa (Nilwala Ganga) | 0.85 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-25 21:03:14 | Thaldena (Mahaweli Ganga) | 1.60 | 🟢 Normal | 0.539 | 🔺 Rising |
| 2026-12-25 21:03:12 | Panadugama (Nilwala Ganga) | 3.62 | 🟢 Normal | -0.011 |  |
| 2026-12-25 21:02:51 | Thawalama (Gin Ganga) | 1.97 | 🟢 Normal | 0.131 | 🔺 Rising |
| 2026-12-25 21:02:38 | Nawalapitiya (Mahaweli Ganga) | 1.18 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-25 21:02:26 | Nakkala (Kumbukkan Oya) | 2.35 | 🟢 Normal | 0.222 | 🔺 Rising |
| 2026-12-25 21:02:18 | Giriulla (Maha Oya) | 1.25 | 🟢 Normal | 0.000 |  |
| 2026-12-25 21:02:16 | Deraniyagala (Kelani Ganga) | 0.43 | 🟢 Normal | -0.020 |  |
| 2026-12-25 21:02:12 | Wellawaya (Kirindi Oya) | 1.35 | 🟢 Normal | 0.000 |  |
| 2026-12-25 21:02:07 | Manampitiya (Mahaweli Ganga) | 3.77 | 🟡 Alert | 0.069 | 🔺 Rising |
| 2026-12-25 21:02:03 | Dunamale (Aththanagalu Oya) | 0.89 | 🟢 Normal | 0.000 |  |
| 2026-12-25 21:01:57 | Glencourse (Kelani Ganga) | 9.06 | 🟢 Normal | -0.030 |  |
| 2026-12-25 21:01:52 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-25 21:01:30 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.52 | 🟢 Normal | 0.000 |  |
| 2026-12-25 21:01:25 | Putupaula (Kalu Ganga) | 0.20 | 🟢 Normal | -0.118 |  |
| 2026-12-25 21:01:24 | Magura (Kalu Ganga) | 2.23 | 🟢 Normal | 0.062 | 🔺 Rising |
| 2026-12-25 21:01:14 | Kuda Oya (Kirindi Oya) | 1.39 | 🟢 Normal | 0.000 |  |
| 2026-12-25 21:01:09 | Moraketiya (Walawe Ganga) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-25 21:01:09 | Moragaswewa (Deduru Oya) | 1.27 | 🟢 Normal | 0.000 |  |
| 2026-12-25 21:00:47 | Peradeniya (Mahaweli Ganga) | 2.02 | 🟢 Normal | -0.042 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-25 21:02:07 | Manampitiya (Mahaweli Ganga) | 3.77 | 🟡 Alert | 0.069 | 🔺 Rising |
| 2026-12-25 21:03:14 | Thaldena (Mahaweli Ganga) | 1.60 | 🟢 Normal | 0.539 | 🔺 Rising |
| 2026-12-25 21:06:49 | Rathnapura (Kalu Ganga) | 1.77 | 🟢 Normal | 0.415 | 🔺 Rising |
| 2026-12-25 21:02:26 | Nakkala (Kumbukkan Oya) | 2.35 | 🟢 Normal | 0.222 | 🔺 Rising |
| 2026-12-25 21:02:51 | Thawalama (Gin Ganga) | 1.97 | 🟢 Normal | 0.131 | 🔺 Rising |
| 2026-12-25 21:01:24 | Magura (Kalu Ganga) | 2.23 | 🟢 Normal | 0.062 | 🔺 Rising |
| 2026-12-25 18:05:02 | Weraganthota (Mahaweli Ganga) | 1.34 | 🟢 Normal | 0.056 | 🔺 Rising |
| 2026-12-25 21:03:21 | Urawa (Nilwala Ganga) | 0.85 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-25 21:02:38 | Nawalapitiya (Mahaweli Ganga) | 1.18 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-25 21:02:12 | Wellawaya (Kirindi Oya) | 1.35 | 🟢 Normal | 0.000 |  |
| 2026-12-25 21:01:09 | Moragaswewa (Deduru Oya) | 1.27 | 🟢 Normal | 0.000 |  |
| 2026-12-25 21:01:52 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-25 21:02:18 | Giriulla (Maha Oya) | 1.25 | 🟢 Normal | 0.000 |  |
| 2026-12-25 21:03:32 | Horowpothana (Yan Oya) | 2.25 | 🟢 Normal | 0.000 |  |
| 2026-12-25 18:05:12 | Galgamuwa (Mee Oya) | 0.27 | 🟢 Normal | 0.000 |  |
| 2026-12-25 21:08:26 | Pitabeddara (Nilwala Ganga) | 1.05 | 🟢 Normal | 0.000 |  |
| 2026-12-25 21:08:02 | Baddegama (Gin Ganga) | 1.80 | 🟢 Normal | 0.000 |  |
| 2026-12-25 21:01:09 | Moraketiya (Walawe Ganga) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-25 21:02:03 | Dunamale (Aththanagalu Oya) | 0.89 | 🟢 Normal | 0.000 |  |
| 2026-12-25 21:04:47 | Katharagama (Menik Ganga) | 0.26 | 🟢 Normal | 0.000 |  |
| 2026-12-25 21:04:52 | Holombuwa (Kelani Ganga) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-12-25 18:00:48 | Thanthirimale (Malwathu Oya) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-25 21:01:14 | Kuda Oya (Kirindi Oya) | 1.39 | 🟢 Normal | 0.000 |  |
| 2026-12-25 21:05:35 | Thanamalwila (Kirindi Oya) | 1.42 | 🟢 Normal | 0.000 |  |
| 2026-12-25 21:01:30 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.52 | 🟢 Normal | 0.000 |  |
| 2026-12-25 21:08:13 | Ellagawa (Kalu Ganga) | 4.72 | 🟢 Normal | -0.009 |  |
| 2026-12-25 21:07:43 | Norwood (Kelani Ganga) | 0.74 | 🟢 Normal | -0.009 |  |
| 2026-12-25 21:06:42 | Badalgama (Maha Oya) | 2.37 | 🟢 Normal | -0.010 |  |
| 2026-12-25 21:05:58 | Kithulgala (Kelani Ganga) | 1.61 | 🟢 Normal | -0.010 |  |
| 2026-12-25 21:03:23 | Hanwella (Kelani Ganga) | 0.82 | 🟢 Normal | -0.011 |  |
| 2026-12-25 21:03:12 | Panadugama (Nilwala Ganga) | 3.62 | 🟢 Normal | -0.011 |  |
| 2026-12-25 21:02:16 | Deraniyagala (Kelani Ganga) | 0.43 | 🟢 Normal | -0.020 |  |
| 2026-12-25 21:01:57 | Glencourse (Kelani Ganga) | 9.06 | 🟢 Normal | -0.030 |  |
| 2026-12-25 21:05:51 | Nagalagam Street (Kelani Ganga) | 0.21 | 🟢 Normal | -0.032 |  |
| 2026-12-25 21:00:47 | Peradeniya (Mahaweli Ganga) | 2.02 | 🟢 Normal | -0.042 |  |
| 2026-12-25 21:04:46 | Thalgahagoda (Nilwala Ganga) | 0.96 | 🟢 Normal | -0.050 |  |
| 2026-12-25 21:08:29 | Padiyathalawa (Maduru Oya) | 2.50 | 🟢 Normal | -0.095 |  |
| 2026-12-25 21:01:25 | Putupaula (Kalu Ganga) | 0.20 | 🟢 Normal | -0.118 |  |
| 2026-12-25 21:06:53 | Siyambalanduwa (Heda Oya) | 3.89 | 🟢 Normal | -0.141 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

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

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)