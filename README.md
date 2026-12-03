# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--03_12:12:01-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **332,427 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Dunamale — Alert; 🟡 Panadugama — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **43** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-03 12:12:01 | Nakkala (Kumbukkan Oya) | 0.89 | 🟢 Normal | 0.000 |  |
| 2026-12-03 12:09:29 | Urawa (Nilwala Ganga) | 1.00 | 🟢 Normal | -0.011 |  |
| 2026-12-03 12:08:44 | Thawalama (Gin Ganga) | 1.89 | 🟢 Normal | -0.065 |  |
| 2026-12-03 12:08:03 | Galgamuwa (Mee Oya) | 0.40 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-03 12:07:35 | Holombuwa (Kelani Ganga) | 0.87 | 🟢 Normal | -0.009 |  |
| 2026-12-03 12:07:16 | Panadugama (Nilwala Ganga) | 5.01 | 🟡 Alert | -0.057 |  |
| 2026-12-03 12:07:10 | Kithulgala (Kelani Ganga) | 1.48 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-03 12:06:27 | Thanthirimale (Malwathu Oya) | 2.38 | 🟢 Normal | -0.018 |  |
| 2026-12-03 12:06:23 | Magura (Kalu Ganga) | 2.98 | 🟢 Normal | -67.925 |  |
| 2026-12-03 12:05:45 | Ellagawa (Kalu Ganga) | 5.90 | 🟢 Normal | -0.093 |  |
| 2026-12-03 12:05:30 | Magura (Kalu Ganga) | 3.98 | 🟢 Normal | -67.925 |  |
| 2026-12-03 12:04:57 | Thalgahagoda (Nilwala Ganga) | 1.35 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-03 12:04:56 | Katharagama (Menik Ganga) | 0.32 | 🟢 Normal | 0.000 |  |
| 2026-12-03 12:04:34 | Thanamalwila (Kirindi Oya) | 1.49 | 🟢 Normal | -0.041 |  |
| 2026-12-03 12:04:18 | Glencourse (Kelani Ganga) | 10.35 | 🟢 Normal | -0.082 |  |
| 2026-12-03 12:04:07 | Padiyathalawa (Maduru Oya) | 1.07 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-03 12:03:29 | Manampitiya (Mahaweli Ganga) | 2.07 | 🟢 Normal | -0.039 |  |
| 2026-12-03 12:03:24 | Baddegama (Gin Ganga) | 2.62 | 🟢 Normal | -0.029 |  |
| 2026-12-03 12:03:14 | Pitabeddara (Nilwala Ganga) | 1.57 | 🟢 Normal | -0.061 |  |
| 2026-12-03 12:03:06 | Thaldena (Mahaweli Ganga) | 0.47 | 🟢 Normal | -0.010 |  |
| 2026-12-03 12:02:57 | Nawalapitiya (Mahaweli Ganga) | 1.22 | 🟢 Normal | -0.009 |  |
| 2026-12-03 12:02:50 | Hanwella (Kelani Ganga) | 2.85 | 🟢 Normal | -0.110 |  |
| 2026-12-03 12:02:48 | Wellawaya (Kirindi Oya) | 1.33 | 🟢 Normal | -0.069 |  |
| 2026-12-03 12:02:35 | Badalgama (Maha Oya) | 3.72 | 🟢 Normal | -0.087 |  |
| 2026-12-03 12:02:15 | Nagalagam Street (Kelani Ganga) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-03 12:02:14 | Deraniyagala (Kelani Ganga) | 0.61 | 🟢 Normal | 0.000 |  |
| 2026-12-03 12:02:12 | Kuda Oya (Kirindi Oya) | 1.69 | 🟢 Normal | 0.000 |  |
| 2026-12-03 12:02:03 | Norwood (Kelani Ganga) | 0.85 | 🟢 Normal | 0.000 |  |
| 2026-12-03 12:01:55 | Nakkala (Kumbukkan Oya) | 0.89 | 🟢 Normal | 0.000 |  |
| 2026-12-03 12:01:49 | Yaka Wewa (Ma Oya) | 1.05 | 🟢 Normal | -0.052 |  |
| 2026-12-03 12:01:47 | Moraketiya (Walawe Ganga) | 1.71 | 🟢 Normal | -0.021 |  |
| 2026-12-03 12:01:43 | Moragaswewa (Deduru Oya) | 0.45 | 🟢 Normal | 0.000 |  |
| 2026-12-03 12:01:43 | Dunamale (Aththanagalu Oya) | 3.36 | 🟡 Alert | -0.042 |  |
| 2026-12-03 12:01:30 | Peradeniya (Mahaweli Ganga) | 2.42 | 🟢 Normal | -0.082 |  |
| 2026-12-03 12:01:30 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.85 | 🟢 Normal | -0.020 |  |
| 2026-12-03 12:01:02 | Putupaula (Kalu Ganga) | 1.21 | 🟢 Normal | -0.020 |  |
| 2026-12-03 12:01:01 | Rathnapura (Kalu Ganga) | 1.96 | 🟢 Normal | 0.000 |  |
| 2026-12-03 12:00:58 | Giriulla (Maha Oya) | 2.43 | 🟢 Normal | -0.050 |  |
| 2026-12-03 12:00:56 | Siyambalanduwa (Heda Oya) | 0.68 | 🟢 Normal | 0.000 |  |
| 2026-12-03 12:00:39 | Nagalagam Street (Kelani Ganga) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-03 12:00:34 | Horowpothana (Yan Oya) | 4.65 | 🟢 Normal | -0.024 |  |
| 2026-12-03 12:00:33 | Weraganthota (Mahaweli Ganga) | -1.85 | 🟢 Normal | -0.010 |  |
| 2026-12-03 12:00:33 | Rathnapura (Kalu Ganga) | 1.96 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-03 12:01:43 | Dunamale (Aththanagalu Oya) | 3.36 | 🟡 Alert | -0.042 |  |
| 2026-12-03 12:07:16 | Panadugama (Nilwala Ganga) | 5.01 | 🟡 Alert | -0.057 |  |
| 2026-12-03 12:04:57 | Thalgahagoda (Nilwala Ganga) | 1.35 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-03 12:08:03 | Galgamuwa (Mee Oya) | 0.40 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-03 12:04:07 | Padiyathalawa (Maduru Oya) | 1.07 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-03 12:07:10 | Kithulgala (Kelani Ganga) | 1.48 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-03 12:12:01 | Nakkala (Kumbukkan Oya) | 0.89 | 🟢 Normal | 0.000 |  |
| 2026-12-03 12:01:43 | Moragaswewa (Deduru Oya) | 0.45 | 🟢 Normal | 0.000 |  |
| 2026-12-03 12:02:03 | Norwood (Kelani Ganga) | 0.85 | 🟢 Normal | 0.000 |  |
| 2026-12-03 12:02:14 | Deraniyagala (Kelani Ganga) | 0.61 | 🟢 Normal | 0.000 |  |
| 2026-12-03 12:02:15 | Nagalagam Street (Kelani Ganga) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-03 12:00:56 | Siyambalanduwa (Heda Oya) | 0.68 | 🟢 Normal | 0.000 |  |
| 2026-12-03 12:04:56 | Katharagama (Menik Ganga) | 0.32 | 🟢 Normal | 0.000 |  |
| 2026-12-03 12:01:01 | Rathnapura (Kalu Ganga) | 1.96 | 🟢 Normal | 0.000 |  |
| 2026-12-03 12:02:12 | Kuda Oya (Kirindi Oya) | 1.69 | 🟢 Normal | 0.000 |  |
| 2026-12-03 12:02:57 | Nawalapitiya (Mahaweli Ganga) | 1.22 | 🟢 Normal | -0.009 |  |
| 2026-12-03 12:07:35 | Holombuwa (Kelani Ganga) | 0.87 | 🟢 Normal | -0.009 |  |
| 2026-12-03 12:03:06 | Thaldena (Mahaweli Ganga) | 0.47 | 🟢 Normal | -0.010 |  |
| 2026-12-03 12:00:33 | Weraganthota (Mahaweli Ganga) | -1.85 | 🟢 Normal | -0.010 |  |
| 2026-12-03 12:09:29 | Urawa (Nilwala Ganga) | 1.00 | 🟢 Normal | -0.011 |  |
| 2026-12-03 12:06:27 | Thanthirimale (Malwathu Oya) | 2.38 | 🟢 Normal | -0.018 |  |
| 2026-12-03 12:01:30 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.85 | 🟢 Normal | -0.020 |  |
| 2026-12-03 12:01:02 | Putupaula (Kalu Ganga) | 1.21 | 🟢 Normal | -0.020 |  |
| 2026-12-03 12:01:47 | Moraketiya (Walawe Ganga) | 1.71 | 🟢 Normal | -0.021 |  |
| 2026-12-03 12:00:34 | Horowpothana (Yan Oya) | 4.65 | 🟢 Normal | -0.024 |  |
| 2026-12-03 12:03:24 | Baddegama (Gin Ganga) | 2.62 | 🟢 Normal | -0.029 |  |
| 2026-12-03 12:03:29 | Manampitiya (Mahaweli Ganga) | 2.07 | 🟢 Normal | -0.039 |  |
| 2026-12-03 12:04:34 | Thanamalwila (Kirindi Oya) | 1.49 | 🟢 Normal | -0.041 |  |
| 2026-12-03 12:00:58 | Giriulla (Maha Oya) | 2.43 | 🟢 Normal | -0.050 |  |
| 2026-12-03 12:01:49 | Yaka Wewa (Ma Oya) | 1.05 | 🟢 Normal | -0.052 |  |
| 2026-12-03 12:03:14 | Pitabeddara (Nilwala Ganga) | 1.57 | 🟢 Normal | -0.061 |  |
| 2026-12-03 12:08:44 | Thawalama (Gin Ganga) | 1.89 | 🟢 Normal | -0.065 |  |
| 2026-12-03 12:02:48 | Wellawaya (Kirindi Oya) | 1.33 | 🟢 Normal | -0.069 |  |
| 2026-12-03 12:01:30 | Peradeniya (Mahaweli Ganga) | 2.42 | 🟢 Normal | -0.082 |  |
| 2026-12-03 12:04:18 | Glencourse (Kelani Ganga) | 10.35 | 🟢 Normal | -0.082 |  |
| 2026-12-03 12:02:35 | Badalgama (Maha Oya) | 3.72 | 🟢 Normal | -0.087 |  |
| 2026-12-03 12:05:45 | Ellagawa (Kalu Ganga) | 5.90 | 🟢 Normal | -0.093 |  |
| 2026-12-03 12:02:50 | Hanwella (Kelani Ganga) | 2.85 | 🟢 Normal | -0.110 |  |
| 2026-12-03 12:06:23 | Magura (Kalu Ganga) | 2.98 | 🟢 Normal | -67.925 |  |

## River Water Level Charts by Station

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)