# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--26_16:19:34-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **353,203 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Manampitiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **39** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-26 16:19:34 | Urawa (Nilwala Ganga) | 0.78 | 🟢 Normal | -0.009 |  |
| 2026-12-26 16:16:26 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.32 | 🟢 Normal | -0.016 |  |
| 2026-12-26 16:12:24 | Galgamuwa (Mee Oya) | 0.28 | 🟢 Normal | 0.015 | 🔺 Rising |
| 2026-12-26 16:11:05 | Moragaswewa (Deduru Oya) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-26 16:10:14 | Peradeniya (Mahaweli Ganga) | 1.95 | 🟢 Normal | 0.061 | 🔺 Rising |
| 2026-12-26 16:09:04 | Kuda Oya (Kirindi Oya) | 1.42 | 🟢 Normal | -0.009 |  |
| 2026-12-26 16:07:53 | Thawalama (Gin Ganga) | 1.70 | 🟢 Normal | -0.020 |  |
| 2026-12-26 16:07:13 | Kithulgala (Kelani Ganga) | 1.42 | 🟢 Normal | 0.000 |  |
| 2026-12-26 16:06:16 | Holombuwa (Kelani Ganga) | 0.49 | 🟢 Normal | -0.010 |  |
| 2026-12-26 16:05:25 | Yaka Wewa (Ma Oya) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-26 16:05:17 | Badalgama (Maha Oya) | 2.44 | 🟢 Normal | -0.010 |  |
| 2026-12-26 16:04:56 | Nagalagam Street (Kelani Ganga) | 0.64 | 🟢 Normal | 0.064 | 🔺 Rising |
| 2026-12-26 16:04:24 | Dunamale (Aththanagalu Oya) | 0.88 | 🟢 Normal | 0.000 |  |
| 2026-12-26 16:03:49 | Giriulla (Maha Oya) | 1.24 | 🟢 Normal | -0.010 |  |
| 2026-12-26 16:03:44 | Ellagawa (Kalu Ganga) | 5.06 | 🟢 Normal | -0.051 |  |
| 2026-12-26 16:03:41 | Norwood (Kelani Ganga) | 0.68 | 🟢 Normal | 0.000 |  |
| 2026-12-26 16:03:38 | Wellawaya (Kirindi Oya) | 1.28 | 🟢 Normal | 0.000 |  |
| 2026-12-26 16:03:28 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-26 16:03:09 | Hanwella (Kelani Ganga) | 0.83 | 🟢 Normal | -0.020 |  |
| 2026-12-26 16:02:58 | Deraniyagala (Kelani Ganga) | 0.41 | 🟢 Normal | 0.000 |  |
| 2026-12-26 16:02:53 | Moragaswewa (Deduru Oya) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-26 16:02:33 | Magura (Kalu Ganga) | 1.92 | 🟢 Normal | -0.052 |  |
| 2026-12-26 16:02:21 | Nawalapitiya (Mahaweli Ganga) | 1.03 | 🟢 Normal | 0.000 |  |
| 2026-12-26 16:02:15 | Putupaula (Kalu Ganga) | 0.73 | 🟢 Normal | 0.044 | 🔺 Rising |
| 2026-12-26 16:02:12 | Glencourse (Kelani Ganga) | 8.98 | 🟢 Normal | -0.011 |  |
| 2026-12-26 16:02:12 | Siyambalanduwa (Heda Oya) | 1.81 | 🟢 Normal | -0.073 |  |
| 2026-12-26 16:02:01 | Manampitiya (Mahaweli Ganga) | 3.70 | 🟡 Alert | 0.000 |  |
| 2026-12-26 16:01:59 | Rathnapura (Kalu Ganga) | 1.61 | 🟢 Normal | 0.082 | 🔺 Rising |
| 2026-12-26 16:01:40 | Horowpothana (Yan Oya) | 2.20 | 🟢 Normal | 0.000 |  |
| 2026-12-26 16:01:30 | Panadugama (Nilwala Ganga) | 4.30 | 🟢 Normal | -0.023 |  |
| 2026-12-26 16:01:28 | Pitabeddara (Nilwala Ganga) | 1.15 | 🟢 Normal | -0.010 |  |
| 2026-12-26 16:01:27 | Moragaswewa (Deduru Oya) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-26 16:01:25 | Katharagama (Menik Ganga) | 0.30 | 🟢 Normal | 0.000 |  |
| 2026-12-26 16:01:13 | Thanamalwila (Kirindi Oya) | 1.38 | 🟢 Normal | -0.010 |  |
| 2026-12-26 16:01:00 | Thanthirimale (Malwathu Oya) | 1.17 | 🟢 Normal | 0.000 |  |
| 2026-12-26 16:00:54 | Padiyathalawa (Maduru Oya) | 1.39 | 🟢 Normal | -0.021 |  |
| 2026-12-26 16:00:52 | Thaldena (Mahaweli Ganga) | 0.99 | 🟢 Normal | -0.021 |  |
| 2026-12-26 16:00:12 | Weraganthota (Mahaweli Ganga) | -0.70 | 🟢 Normal | -0.166 |  |
| 2026-12-26 16:00:12 | Nakkala (Kumbukkan Oya) | 1.56 | 🟢 Normal | -0.021 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-26 16:02:01 | Manampitiya (Mahaweli Ganga) | 3.70 | 🟡 Alert | 0.000 |  |
| 2026-12-26 16:01:59 | Rathnapura (Kalu Ganga) | 1.61 | 🟢 Normal | 0.082 | 🔺 Rising |
| 2026-12-26 16:04:56 | Nagalagam Street (Kelani Ganga) | 0.64 | 🟢 Normal | 0.064 | 🔺 Rising |
| 2026-12-26 16:10:14 | Peradeniya (Mahaweli Ganga) | 1.95 | 🟢 Normal | 0.061 | 🔺 Rising |
| 2026-12-26 16:02:15 | Putupaula (Kalu Ganga) | 0.73 | 🟢 Normal | 0.044 | 🔺 Rising |
| 2026-12-26 16:12:24 | Galgamuwa (Mee Oya) | 0.28 | 🟢 Normal | 0.015 | 🔺 Rising |
| 2026-12-26 16:07:13 | Kithulgala (Kelani Ganga) | 1.42 | 🟢 Normal | 0.000 |  |
| 2026-12-26 16:03:38 | Wellawaya (Kirindi Oya) | 1.28 | 🟢 Normal | 0.000 |  |
| 2026-12-26 16:11:05 | Moragaswewa (Deduru Oya) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-26 16:02:21 | Nawalapitiya (Mahaweli Ganga) | 1.03 | 🟢 Normal | 0.000 |  |
| 2026-12-26 16:05:25 | Yaka Wewa (Ma Oya) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-26 16:01:40 | Horowpothana (Yan Oya) | 2.20 | 🟢 Normal | 0.000 |  |
| 2026-12-26 16:03:41 | Norwood (Kelani Ganga) | 0.68 | 🟢 Normal | 0.000 |  |
| 2026-12-26 16:02:58 | Deraniyagala (Kelani Ganga) | 0.41 | 🟢 Normal | 0.000 |  |
| 2026-12-26 16:03:28 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-26 16:04:24 | Dunamale (Aththanagalu Oya) | 0.88 | 🟢 Normal | 0.000 |  |
| 2026-12-26 16:01:25 | Katharagama (Menik Ganga) | 0.30 | 🟢 Normal | 0.000 |  |
| 2026-12-26 16:01:00 | Thanthirimale (Malwathu Oya) | 1.17 | 🟢 Normal | 0.000 |  |
| 2026-12-26 15:14:49 | Thalgahagoda (Nilwala Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-26 16:09:04 | Kuda Oya (Kirindi Oya) | 1.42 | 🟢 Normal | -0.009 |  |
| 2026-12-26 16:19:34 | Urawa (Nilwala Ganga) | 0.78 | 🟢 Normal | -0.009 |  |
| 2026-12-26 16:03:49 | Giriulla (Maha Oya) | 1.24 | 🟢 Normal | -0.010 |  |
| 2026-12-26 16:05:17 | Badalgama (Maha Oya) | 2.44 | 🟢 Normal | -0.010 |  |
| 2026-12-26 16:01:13 | Thanamalwila (Kirindi Oya) | 1.38 | 🟢 Normal | -0.010 |  |
| 2026-12-26 16:01:28 | Pitabeddara (Nilwala Ganga) | 1.15 | 🟢 Normal | -0.010 |  |
| 2026-12-26 16:06:16 | Holombuwa (Kelani Ganga) | 0.49 | 🟢 Normal | -0.010 |  |
| 2026-12-26 16:02:12 | Glencourse (Kelani Ganga) | 8.98 | 🟢 Normal | -0.011 |  |
| 2026-12-26 16:16:26 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.32 | 🟢 Normal | -0.016 |  |
| 2026-12-26 16:07:53 | Thawalama (Gin Ganga) | 1.70 | 🟢 Normal | -0.020 |  |
| 2026-12-26 16:03:09 | Hanwella (Kelani Ganga) | 0.83 | 🟢 Normal | -0.020 |  |
| 2026-12-26 16:00:12 | Nakkala (Kumbukkan Oya) | 1.56 | 🟢 Normal | -0.021 |  |
| 2026-12-26 16:00:54 | Padiyathalawa (Maduru Oya) | 1.39 | 🟢 Normal | -0.021 |  |
| 2026-12-26 16:00:52 | Thaldena (Mahaweli Ganga) | 0.99 | 🟢 Normal | -0.021 |  |
| 2026-12-26 16:01:30 | Panadugama (Nilwala Ganga) | 4.30 | 🟢 Normal | -0.023 |  |
| 2026-12-26 15:08:21 | Baddegama (Gin Ganga) | 2.03 | 🟢 Normal | -0.029 |  |
| 2026-12-26 16:03:44 | Ellagawa (Kalu Ganga) | 5.06 | 🟢 Normal | -0.051 |  |
| 2026-12-26 16:02:33 | Magura (Kalu Ganga) | 1.92 | 🟢 Normal | -0.052 |  |
| 2026-12-26 16:02:12 | Siyambalanduwa (Heda Oya) | 1.81 | 🟢 Normal | -0.073 |  |
| 2026-12-26 16:00:12 | Weraganthota (Mahaweli Ganga) | -0.70 | 🟢 Normal | -0.166 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)