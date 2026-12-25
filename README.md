# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--25_19:16:37-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **352,410 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Manampitiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **35** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-25 19:16:37 | Urawa (Nilwala Ganga) | 0.81 | 🟢 Normal | 0.017 | 🔺 Rising |
| 2026-12-25 19:14:07 | Katharagama (Menik Ganga) | 0.26 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-25 19:13:33 | Rathnapura (Kalu Ganga) | 1.16 | 🟢 Normal | 0.017 | 🔺 Rising |
| 2026-12-25 19:10:45 | Pitabeddara (Nilwala Ganga) | 1.07 | 🟢 Normal | -0.009 |  |
| 2026-12-25 19:10:27 | Putupaula (Kalu Ganga) | 0.45 | 🟢 Normal | -0.088 |  |
| 2026-12-25 19:09:38 | Baddegama (Gin Ganga) | 1.82 | 🟢 Normal | -0.010 |  |
| 2026-12-25 19:09:07 | Ellagawa (Kalu Ganga) | 4.74 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-25 19:07:05 | Panadugama (Nilwala Ganga) | 3.64 | 🟢 Normal | -0.010 |  |
| 2026-12-25 19:07:03 | Peradeniya (Mahaweli Ganga) | 2.08 | 🟢 Normal | -0.018 |  |
| 2026-12-25 19:06:43 | Badalgama (Maha Oya) | 2.38 | 🟢 Normal | -0.009 |  |
| 2026-12-25 19:06:43 | Nagalagam Street (Kelani Ganga) | 0.27 | 🟢 Normal | -0.029 |  |
| 2026-12-25 19:06:24 | Giriulla (Maha Oya) | 1.25 | 🟢 Normal | 0.028 | 🔺 Rising |
| 2026-12-25 19:06:24 | Thawalama (Gin Ganga) | 1.80 | 🟢 Normal | 0.100 | 🔺 Rising |
| 2026-12-25 19:06:23 | Hanwella (Kelani Ganga) | 0.84 | 🟢 Normal | 0.000 |  |
| 2026-12-25 19:05:46 | Norwood (Kelani Ganga) | 0.75 | 🟢 Normal | 0.032 | 🔺 Rising |
| 2026-12-25 19:05:22 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.50 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-25 19:05:05 | Siyambalanduwa (Heda Oya) | 3.83 | 🟢 Normal | 0.899 | 🔺 Rising |
| 2026-12-25 19:04:45 | Glencourse (Kelani Ganga) | 9.12 | 🟢 Normal | -0.010 |  |
| 2026-12-25 19:04:36 | Padiyathalawa (Maduru Oya) | 3.00 | 🟢 Normal | -0.641 |  |
| 2026-12-25 19:04:34 | Thanamalwila (Kirindi Oya) | 1.41 | 🟢 Normal | 0.000 |  |
| 2026-12-25 19:04:17 | Dunamale (Aththanagalu Oya) | 0.89 | 🟢 Normal | 0.000 |  |
| 2026-12-25 19:03:19 | Holombuwa (Kelani Ganga) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-12-25 19:02:45 | Kithulgala (Kelani Ganga) | 1.60 | 🟢 Normal | -0.029 |  |
| 2026-12-25 19:02:41 | Manampitiya (Mahaweli Ganga) | 3.63 | 🟡 Alert | -0.020 |  |
| 2026-12-25 19:02:39 | Deraniyagala (Kelani Ganga) | 0.50 | 🟢 Normal | -0.010 |  |
| 2026-12-25 19:02:27 | Horowpothana (Yan Oya) | 2.25 | 🟢 Normal | 0.000 |  |
| 2026-12-25 19:02:26 | Nawalapitiya (Mahaweli Ganga) | 1.17 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-25 19:02:04 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-25 19:01:44 | Nakkala (Kumbukkan Oya) | 1.69 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-25 19:01:40 | Kuda Oya (Kirindi Oya) | 1.39 | 🟢 Normal | 0.000 |  |
| 2026-12-25 19:01:17 | Moragaswewa (Deduru Oya) | 1.27 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-25 19:01:14 | Thaldena (Mahaweli Ganga) | 1.20 | 🟢 Normal | 0.056 | 🔺 Rising |
| 2026-12-25 19:01:12 | Moraketiya (Walawe Ganga) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-25 19:00:38 | Wellawaya (Kirindi Oya) | 1.35 | 🟢 Normal | 0.000 |  |
| 2026-12-25 19:00:12 | Magura (Kalu Ganga) | 2.06 | 🟢 Normal | 0.176 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-25 19:02:41 | Manampitiya (Mahaweli Ganga) | 3.63 | 🟡 Alert | -0.020 |  |
| 2026-12-25 19:05:05 | Siyambalanduwa (Heda Oya) | 3.83 | 🟢 Normal | 0.899 | 🔺 Rising |
| 2026-12-25 19:00:12 | Magura (Kalu Ganga) | 2.06 | 🟢 Normal | 0.176 | 🔺 Rising |
| 2026-12-25 19:06:24 | Thawalama (Gin Ganga) | 1.80 | 🟢 Normal | 0.100 | 🔺 Rising |
| 2026-12-25 19:01:14 | Thaldena (Mahaweli Ganga) | 1.20 | 🟢 Normal | 0.056 | 🔺 Rising |
| 2026-12-25 18:05:02 | Weraganthota (Mahaweli Ganga) | 1.34 | 🟢 Normal | 0.056 | 🔺 Rising |
| 2026-12-25 19:05:46 | Norwood (Kelani Ganga) | 0.75 | 🟢 Normal | 0.032 | 🔺 Rising |
| 2026-12-25 19:01:44 | Nakkala (Kumbukkan Oya) | 1.69 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-25 19:06:24 | Giriulla (Maha Oya) | 1.25 | 🟢 Normal | 0.028 | 🔺 Rising |
| 2026-12-25 19:05:22 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.50 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-25 19:13:33 | Rathnapura (Kalu Ganga) | 1.16 | 🟢 Normal | 0.017 | 🔺 Rising |
| 2026-12-25 19:16:37 | Urawa (Nilwala Ganga) | 0.81 | 🟢 Normal | 0.017 | 🔺 Rising |
| 2026-12-25 19:01:17 | Moragaswewa (Deduru Oya) | 1.27 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-25 19:02:26 | Nawalapitiya (Mahaweli Ganga) | 1.17 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-25 19:09:07 | Ellagawa (Kalu Ganga) | 4.74 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-25 19:14:07 | Katharagama (Menik Ganga) | 0.26 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-25 19:00:38 | Wellawaya (Kirindi Oya) | 1.35 | 🟢 Normal | 0.000 |  |
| 2026-12-25 19:02:04 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-25 19:02:27 | Horowpothana (Yan Oya) | 2.25 | 🟢 Normal | 0.000 |  |
| 2026-12-25 18:05:12 | Galgamuwa (Mee Oya) | 0.27 | 🟢 Normal | 0.000 |  |
| 2026-12-25 19:06:23 | Hanwella (Kelani Ganga) | 0.84 | 🟢 Normal | 0.000 |  |
| 2026-12-25 19:01:12 | Moraketiya (Walawe Ganga) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-25 19:04:17 | Dunamale (Aththanagalu Oya) | 0.89 | 🟢 Normal | 0.000 |  |
| 2026-12-25 19:03:19 | Holombuwa (Kelani Ganga) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-12-25 18:00:48 | Thanthirimale (Malwathu Oya) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-25 19:01:40 | Kuda Oya (Kirindi Oya) | 1.39 | 🟢 Normal | 0.000 |  |
| 2026-12-25 19:04:34 | Thanamalwila (Kirindi Oya) | 1.41 | 🟢 Normal | 0.000 |  |
| 2026-12-25 19:10:45 | Pitabeddara (Nilwala Ganga) | 1.07 | 🟢 Normal | -0.009 |  |
| 2026-12-25 19:06:43 | Badalgama (Maha Oya) | 2.38 | 🟢 Normal | -0.009 |  |
| 2026-12-25 19:04:45 | Glencourse (Kelani Ganga) | 9.12 | 🟢 Normal | -0.010 |  |
| 2026-12-25 18:02:39 | Thalgahagoda (Nilwala Ganga) | 0.93 | 🟢 Normal | -0.010 |  |
| 2026-12-25 19:02:39 | Deraniyagala (Kelani Ganga) | 0.50 | 🟢 Normal | -0.010 |  |
| 2026-12-25 19:09:38 | Baddegama (Gin Ganga) | 1.82 | 🟢 Normal | -0.010 |  |
| 2026-12-25 19:07:05 | Panadugama (Nilwala Ganga) | 3.64 | 🟢 Normal | -0.010 |  |
| 2026-12-25 19:07:03 | Peradeniya (Mahaweli Ganga) | 2.08 | 🟢 Normal | -0.018 |  |
| 2026-12-25 19:06:43 | Nagalagam Street (Kelani Ganga) | 0.27 | 🟢 Normal | -0.029 |  |
| 2026-12-25 19:02:45 | Kithulgala (Kelani Ganga) | 1.60 | 🟢 Normal | -0.029 |  |
| 2026-12-25 19:10:27 | Putupaula (Kalu Ganga) | 0.45 | 🟢 Normal | -0.088 |  |
| 2026-12-25 19:04:36 | Padiyathalawa (Maduru Oya) | 3.00 | 🟢 Normal | -0.641 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)