# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--12_07:26:55-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **340,281 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Manampitiya — Alert; 🟡 Thanthirimale — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **39** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-12 07:26:55 | Pitabeddara (Nilwala Ganga) | 1.07 | 🟢 Normal | -0.007 |  |
| 2026-12-12 07:18:01 | Thawalama (Gin Ganga) | 1.63 | 🟢 Normal | -0.041 |  |
| 2026-12-12 07:16:43 | Baddegama (Gin Ganga) | 1.33 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-12 07:12:57 | Urawa (Nilwala Ganga) | 0.79 | 🟢 Normal | 0.000 |  |
| 2026-12-12 07:11:47 | Giriulla (Maha Oya) | 1.77 | 🟢 Normal | -0.009 |  |
| 2026-12-12 07:11:37 | Thaldena (Mahaweli Ganga) | 0.99 | 🟢 Normal | 0.000 |  |
| 2026-12-12 07:11:08 | Holombuwa (Kelani Ganga) | 0.81 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-12 07:10:36 | Kithulgala (Kelani Ganga) | 1.90 | 🟢 Normal | 0.330 | 🔺 Rising |
| 2026-12-12 07:09:58 | Magura (Kalu Ganga) | 1.56 | 🟢 Normal | 0.018 | 🔺 Rising |
| 2026-12-12 07:08:00 | Panadugama (Nilwala Ganga) | 3.34 | 🟢 Normal | -0.023 |  |
| 2026-12-12 07:07:58 | Weraganthota (Mahaweli Ganga) | -0.10 | 🟢 Normal | 36.000 | 🔺 Rising |
| 2026-12-12 07:07:57 | Weraganthota (Mahaweli Ganga) | -0.11 | 🟢 Normal | 36.000 | 🔺 Rising |
| 2026-12-12 07:07:53 | Peradeniya (Mahaweli Ganga) | 3.40 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-12 07:06:55 | Putupaula (Kalu Ganga) | 0.74 | 🟢 Normal | -0.029 |  |
| 2026-12-12 07:06:18 | Glencourse (Kelani Ganga) | 9.82 | 🟢 Normal | -0.028 |  |
| 2026-12-12 07:06:13 | Katharagama (Menik Ganga) | 1.18 | 🟢 Normal | 0.000 |  |
| 2026-12-12 07:05:54 | Moraketiya (Walawe Ganga) | 1.07 | 🟢 Normal | 0.000 |  |
| 2026-12-12 07:05:48 | Thanamalwila (Kirindi Oya) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-12 07:05:32 | Kuda Oya (Kirindi Oya) | 1.61 | 🟢 Normal | 0.000 |  |
| 2026-12-12 07:05:17 | Nagalagam Street (Kelani Ganga) | 0.46 | 🟢 Normal | -0.088 |  |
| 2026-12-12 07:05:12 | Badalgama (Maha Oya) | 3.01 | 🟢 Normal | -0.010 |  |
| 2026-12-12 07:05:00 | Manampitiya (Mahaweli Ganga) | 3.21 | 🟡 Alert | -0.029 |  |
| 2026-12-12 07:03:37 | Wellawaya (Kirindi Oya) | 1.01 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-12 07:03:05 | Ellagawa (Kalu Ganga) | 4.89 | 🟢 Normal | -0.020 |  |
| 2026-12-12 07:03:04 | Hanwella (Kelani Ganga) | 1.62 | 🟢 Normal | -0.011 |  |
| 2026-12-12 07:02:38 | Norwood (Kelani Ganga) | 0.81 | 🟢 Normal | -0.010 |  |
| 2026-12-12 07:02:34 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.34 | 🟢 Normal | -0.421 |  |
| 2026-12-12 07:02:27 | Padiyathalawa (Maduru Oya) | 1.16 | 🟢 Normal | 0.000 |  |
| 2026-12-12 07:02:23 | Deraniyagala (Kelani Ganga) | 0.57 | 🟢 Normal | -0.020 |  |
| 2026-12-12 07:02:20 | Nawalapitiya (Mahaweli Ganga) | 1.23 | 🟢 Normal | -0.010 |  |
| 2026-12-12 07:02:20 | Nakkala (Kumbukkan Oya) | 1.57 | 🟢 Normal | -0.011 |  |
| 2026-12-12 07:01:53 | Galgamuwa (Mee Oya) | 0.40 | 🟢 Normal | 0.000 |  |
| 2026-12-12 07:01:43 | Horowpothana (Yan Oya) | 2.33 | 🟢 Normal | 0.023 | 🔺 Rising |
| 2026-12-12 07:01:38 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | -0.010 |  |
| 2026-12-12 07:01:13 | Rathnapura (Kalu Ganga) | 1.36 | 🟢 Normal | 0.000 |  |
| 2026-12-12 07:01:11 | Moragaswewa (Deduru Oya) | 1.61 | 🟢 Normal | -0.010 |  |
| 2026-12-12 07:00:58 | Dunamale (Aththanagalu Oya) | 1.41 | 🟢 Normal | -0.022 |  |
| 2026-12-12 07:00:47 | Thanthirimale (Malwathu Oya) | 6.68 | 🟡 Alert | -0.030 |  |
| 2026-12-12 07:00:16 | Siyambalanduwa (Heda Oya) | 1.05 | 🟢 Normal | -0.010 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-12 07:05:00 | Manampitiya (Mahaweli Ganga) | 3.21 | 🟡 Alert | -0.029 |  |
| 2026-12-12 07:00:47 | Thanthirimale (Malwathu Oya) | 6.68 | 🟡 Alert | -0.030 |  |
| 2026-12-12 07:07:58 | Weraganthota (Mahaweli Ganga) | -0.10 | 🟢 Normal | 36.000 | 🔺 Rising |
| 2026-12-12 07:10:36 | Kithulgala (Kelani Ganga) | 1.90 | 🟢 Normal | 0.330 | 🔺 Rising |
| 2026-12-12 06:15:20 | Thalgahagoda (Nilwala Ganga) | 0.82 | 🟢 Normal | 0.048 | 🔺 Rising |
| 2026-12-12 07:01:43 | Horowpothana (Yan Oya) | 2.33 | 🟢 Normal | 0.023 | 🔺 Rising |
| 2026-12-12 07:09:58 | Magura (Kalu Ganga) | 1.56 | 🟢 Normal | 0.018 | 🔺 Rising |
| 2026-12-12 07:03:37 | Wellawaya (Kirindi Oya) | 1.01 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-12 07:11:08 | Holombuwa (Kelani Ganga) | 0.81 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-12 07:07:53 | Peradeniya (Mahaweli Ganga) | 3.40 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-12 07:16:43 | Baddegama (Gin Ganga) | 1.33 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-12 07:01:53 | Galgamuwa (Mee Oya) | 0.40 | 🟢 Normal | 0.000 |  |
| 2026-12-12 07:02:27 | Padiyathalawa (Maduru Oya) | 1.16 | 🟢 Normal | 0.000 |  |
| 2026-12-12 07:05:54 | Moraketiya (Walawe Ganga) | 1.07 | 🟢 Normal | 0.000 |  |
| 2026-12-12 07:11:37 | Thaldena (Mahaweli Ganga) | 0.99 | 🟢 Normal | 0.000 |  |
| 2026-12-12 07:06:13 | Katharagama (Menik Ganga) | 1.18 | 🟢 Normal | 0.000 |  |
| 2026-12-12 07:01:13 | Rathnapura (Kalu Ganga) | 1.36 | 🟢 Normal | 0.000 |  |
| 2026-12-12 07:12:57 | Urawa (Nilwala Ganga) | 0.79 | 🟢 Normal | 0.000 |  |
| 2026-12-12 07:05:32 | Kuda Oya (Kirindi Oya) | 1.61 | 🟢 Normal | 0.000 |  |
| 2026-12-12 07:05:48 | Thanamalwila (Kirindi Oya) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-12 07:26:55 | Pitabeddara (Nilwala Ganga) | 1.07 | 🟢 Normal | -0.007 |  |
| 2026-12-12 07:11:47 | Giriulla (Maha Oya) | 1.77 | 🟢 Normal | -0.009 |  |
| 2026-12-12 07:05:12 | Badalgama (Maha Oya) | 3.01 | 🟢 Normal | -0.010 |  |
| 2026-12-12 07:02:38 | Norwood (Kelani Ganga) | 0.81 | 🟢 Normal | -0.010 |  |
| 2026-12-12 07:00:16 | Siyambalanduwa (Heda Oya) | 1.05 | 🟢 Normal | -0.010 |  |
| 2026-12-12 07:01:38 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | -0.010 |  |
| 2026-12-12 07:01:11 | Moragaswewa (Deduru Oya) | 1.61 | 🟢 Normal | -0.010 |  |
| 2026-12-12 07:02:20 | Nawalapitiya (Mahaweli Ganga) | 1.23 | 🟢 Normal | -0.010 |  |
| 2026-12-12 07:03:04 | Hanwella (Kelani Ganga) | 1.62 | 🟢 Normal | -0.011 |  |
| 2026-12-12 07:02:20 | Nakkala (Kumbukkan Oya) | 1.57 | 🟢 Normal | -0.011 |  |
| 2026-12-12 07:03:05 | Ellagawa (Kalu Ganga) | 4.89 | 🟢 Normal | -0.020 |  |
| 2026-12-12 07:02:23 | Deraniyagala (Kelani Ganga) | 0.57 | 🟢 Normal | -0.020 |  |
| 2026-12-12 07:00:58 | Dunamale (Aththanagalu Oya) | 1.41 | 🟢 Normal | -0.022 |  |
| 2026-12-12 07:08:00 | Panadugama (Nilwala Ganga) | 3.34 | 🟢 Normal | -0.023 |  |
| 2026-12-12 07:06:18 | Glencourse (Kelani Ganga) | 9.82 | 🟢 Normal | -0.028 |  |
| 2026-12-12 07:06:55 | Putupaula (Kalu Ganga) | 0.74 | 🟢 Normal | -0.029 |  |
| 2026-12-12 07:18:01 | Thawalama (Gin Ganga) | 1.63 | 🟢 Normal | -0.041 |  |
| 2026-12-12 07:05:17 | Nagalagam Street (Kelani Ganga) | 0.46 | 🟢 Normal | -0.088 |  |
| 2026-12-12 07:02:34 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.34 | 🟢 Normal | -0.421 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)