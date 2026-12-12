# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--12_18:12:14-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **340,716 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Manampitiya — Alert; 🟡 Thanthirimale — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **40** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-12 18:12:14 | Urawa (Nilwala Ganga) | 0.77 | 🟢 Normal | 0.000 |  |
| 2026-12-12 18:08:13 | Padiyathalawa (Maduru Oya) | 1.25 | 🟢 Normal | -0.675 |  |
| 2026-12-12 18:08:03 | Katharagama (Menik Ganga) | 0.77 | 🟢 Normal | 0.000 |  |
| 2026-12-12 18:07:50 | Rathnapura (Kalu Ganga) | 1.92 | 🟢 Normal | 0.357 | 🔺 Rising |
| 2026-12-12 18:07:44 | Holombuwa (Kelani Ganga) | 0.78 | 🟢 Normal | -0.010 |  |
| 2026-12-12 18:07:35 | Nagalagam Street (Kelani Ganga) | 0.49 | 🟢 Normal | -0.061 |  |
| 2026-12-12 18:07:15 | Magura (Kalu Ganga) | 1.50 | 🟢 Normal | 0.023 | 🔺 Rising |
| 2026-12-12 18:07:02 | Pitabeddara (Nilwala Ganga) | 1.01 | 🟢 Normal | 0.000 |  |
| 2026-12-12 18:06:58 | Kithulgala (Kelani Ganga) | 1.75 | 🟢 Normal | -0.046 |  |
| 2026-12-12 18:06:46 | Glencourse (Kelani Ganga) | 9.80 | 🟢 Normal | 0.052 | 🔺 Rising |
| 2026-12-12 18:06:44 | Weraganthota (Mahaweli Ganga) | -0.02 | 🟢 Normal | 0.000 |  |
| 2026-12-12 18:05:21 | Deraniyagala (Kelani Ganga) | 0.55 | 🟢 Normal | 0.048 | 🔺 Rising |
| 2026-12-12 18:05:19 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-12 18:05:11 | Pitabeddara (Nilwala Ganga) | 1.01 | 🟢 Normal | 0.000 |  |
| 2026-12-12 18:05:09 | Horowpothana (Yan Oya) | 2.46 | 🟢 Normal | -0.021 |  |
| 2026-12-12 18:04:26 | Nakkala (Kumbukkan Oya) | 2.20 | 🟢 Normal | 0.345 | 🔺 Rising |
| 2026-12-12 18:03:46 | Dunamale (Aththanagalu Oya) | 1.28 | 🟢 Normal | -0.010 |  |
| 2026-12-12 18:03:37 | Panadugama (Nilwala Ganga) | 3.36 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-12 18:03:31 | Badalgama (Maha Oya) | 2.96 | 🟢 Normal | 0.000 |  |
| 2026-12-12 18:03:18 | Thawalama (Gin Ganga) | 1.60 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-12 18:03:17 | Norwood (Kelani Ganga) | 0.89 | 🟢 Normal | 0.059 | 🔺 Rising |
| 2026-12-12 18:03:03 | Moragaswewa (Deduru Oya) | 1.39 | 🟢 Normal | -0.021 |  |
| 2026-12-12 18:02:49 | Manampitiya (Mahaweli Ganga) | 3.05 | 🟡 Alert | -0.069 |  |
| 2026-12-12 18:02:44 | Nawalapitiya (Mahaweli Ganga) | 1.22 | 🟢 Normal | 0.000 |  |
| 2026-12-12 18:02:42 | Galgamuwa (Mee Oya) | 0.35 | 🟢 Normal | 0.000 |  |
| 2026-12-12 18:02:28 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.20 | 🟢 Normal | -0.031 |  |
| 2026-12-12 18:02:25 | Hanwella (Kelani Ganga) | 1.52 | 🟢 Normal | -0.010 |  |
| 2026-12-12 18:02:20 | Thanamalwila (Kirindi Oya) | 0.94 | 🟢 Normal | -0.020 |  |
| 2026-12-12 18:02:16 | Kuda Oya (Kirindi Oya) | 1.57 | 🟢 Normal | -0.010 |  |
| 2026-12-12 18:02:07 | Peradeniya (Mahaweli Ganga) | 3.45 | 🟢 Normal | 0.044 | 🔺 Rising |
| 2026-12-12 18:02:02 | Baddegama (Gin Ganga) | 1.22 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-12 18:01:58 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-12 18:01:47 | Giriulla (Maha Oya) | 1.72 | 🟢 Normal | -0.012 |  |
| 2026-12-12 18:01:18 | Thaldena (Mahaweli Ganga) | 1.25 | 🟢 Normal | -0.031 |  |
| 2026-12-12 18:01:15 | Ellagawa (Kalu Ganga) | 5.00 | 🟢 Normal | 0.142 | 🔺 Rising |
| 2026-12-12 18:00:44 | Thanthirimale (Malwathu Oya) | 6.00 | 🟡 Alert | -0.071 |  |
| 2026-12-12 18:00:44 | Wellawaya (Kirindi Oya) | 1.07 | 🟢 Normal | 0.000 |  |
| 2026-12-12 18:00:34 | Siyambalanduwa (Heda Oya) | 1.74 | 🟢 Normal | -0.060 |  |
| 2026-12-12 18:00:31 | Putupaula (Kalu Ganga) | 0.71 | 🟢 Normal | -0.021 |  |
| 2026-12-12 18:00:09 | Thalgahagoda (Nilwala Ganga) | 0.74 | 🟢 Normal | 0.043 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-12 18:02:49 | Manampitiya (Mahaweli Ganga) | 3.05 | 🟡 Alert | -0.069 |  |
| 2026-12-12 18:00:44 | Thanthirimale (Malwathu Oya) | 6.00 | 🟡 Alert | -0.071 |  |
| 2026-12-12 18:07:50 | Rathnapura (Kalu Ganga) | 1.92 | 🟢 Normal | 0.357 | 🔺 Rising |
| 2026-12-12 18:04:26 | Nakkala (Kumbukkan Oya) | 2.20 | 🟢 Normal | 0.345 | 🔺 Rising |
| 2026-12-12 18:01:15 | Ellagawa (Kalu Ganga) | 5.00 | 🟢 Normal | 0.142 | 🔺 Rising |
| 2026-12-12 18:03:17 | Norwood (Kelani Ganga) | 0.89 | 🟢 Normal | 0.059 | 🔺 Rising |
| 2026-12-12 18:06:46 | Glencourse (Kelani Ganga) | 9.80 | 🟢 Normal | 0.052 | 🔺 Rising |
| 2026-12-12 18:05:21 | Deraniyagala (Kelani Ganga) | 0.55 | 🟢 Normal | 0.048 | 🔺 Rising |
| 2026-12-12 18:02:07 | Peradeniya (Mahaweli Ganga) | 3.45 | 🟢 Normal | 0.044 | 🔺 Rising |
| 2026-12-12 18:00:09 | Thalgahagoda (Nilwala Ganga) | 0.74 | 🟢 Normal | 0.043 | 🔺 Rising |
| 2026-12-12 18:02:02 | Baddegama (Gin Ganga) | 1.22 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-12 18:07:15 | Magura (Kalu Ganga) | 1.50 | 🟢 Normal | 0.023 | 🔺 Rising |
| 2026-12-12 18:03:18 | Thawalama (Gin Ganga) | 1.60 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-12 18:03:37 | Panadugama (Nilwala Ganga) | 3.36 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-12 18:06:44 | Weraganthota (Mahaweli Ganga) | -0.02 | 🟢 Normal | 0.000 |  |
| 2026-12-12 18:00:44 | Wellawaya (Kirindi Oya) | 1.07 | 🟢 Normal | 0.000 |  |
| 2026-12-12 18:02:44 | Nawalapitiya (Mahaweli Ganga) | 1.22 | 🟢 Normal | 0.000 |  |
| 2026-12-12 18:01:58 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-12 18:02:42 | Galgamuwa (Mee Oya) | 0.35 | 🟢 Normal | 0.000 |  |
| 2026-12-12 18:07:02 | Pitabeddara (Nilwala Ganga) | 1.01 | 🟢 Normal | 0.000 |  |
| 2026-12-12 18:05:19 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-12 18:08:03 | Katharagama (Menik Ganga) | 0.77 | 🟢 Normal | 0.000 |  |
| 2026-12-12 18:03:31 | Badalgama (Maha Oya) | 2.96 | 🟢 Normal | 0.000 |  |
| 2026-12-12 18:12:14 | Urawa (Nilwala Ganga) | 0.77 | 🟢 Normal | 0.000 |  |
| 2026-12-12 18:07:44 | Holombuwa (Kelani Ganga) | 0.78 | 🟢 Normal | -0.010 |  |
| 2026-12-12 18:03:46 | Dunamale (Aththanagalu Oya) | 1.28 | 🟢 Normal | -0.010 |  |
| 2026-12-12 18:02:16 | Kuda Oya (Kirindi Oya) | 1.57 | 🟢 Normal | -0.010 |  |
| 2026-12-12 18:02:25 | Hanwella (Kelani Ganga) | 1.52 | 🟢 Normal | -0.010 |  |
| 2026-12-12 18:01:47 | Giriulla (Maha Oya) | 1.72 | 🟢 Normal | -0.012 |  |
| 2026-12-12 18:02:20 | Thanamalwila (Kirindi Oya) | 0.94 | 🟢 Normal | -0.020 |  |
| 2026-12-12 18:03:03 | Moragaswewa (Deduru Oya) | 1.39 | 🟢 Normal | -0.021 |  |
| 2026-12-12 18:05:09 | Horowpothana (Yan Oya) | 2.46 | 🟢 Normal | -0.021 |  |
| 2026-12-12 18:00:31 | Putupaula (Kalu Ganga) | 0.71 | 🟢 Normal | -0.021 |  |
| 2026-12-12 18:02:28 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.20 | 🟢 Normal | -0.031 |  |
| 2026-12-12 18:01:18 | Thaldena (Mahaweli Ganga) | 1.25 | 🟢 Normal | -0.031 |  |
| 2026-12-12 18:06:58 | Kithulgala (Kelani Ganga) | 1.75 | 🟢 Normal | -0.046 |  |
| 2026-12-12 18:00:34 | Siyambalanduwa (Heda Oya) | 1.74 | 🟢 Normal | -0.060 |  |
| 2026-12-12 18:07:35 | Nagalagam Street (Kelani Ganga) | 0.49 | 🟢 Normal | -0.061 |  |
| 2026-12-12 18:08:13 | Padiyathalawa (Maduru Oya) | 1.25 | 🟢 Normal | -0.675 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)