# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--11_09:20:33-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **339,457 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟠 Thanthirimale — Minor Flood; 🟡 Manampitiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **39** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-11 09:20:33 | Magura (Kalu Ganga) | 1.51 | 🟢 Normal | -0.017 |  |
| 2026-12-11 09:18:27 | Padiyathalawa (Maduru Oya) | 1.38 | 🟢 Normal | -0.008 |  |
| 2026-12-11 09:17:42 | Ellagawa (Kalu Ganga) | 5.10 | 🟢 Normal | -0.009 |  |
| 2026-12-11 09:11:14 | Rathnapura (Kalu Ganga) | 1.53 | 🟢 Normal | -0.017 |  |
| 2026-12-11 09:08:51 | Galgamuwa (Mee Oya) | 1.99 | 🟢 Normal | -0.010 |  |
| 2026-12-11 09:08:28 | Weraganthota (Mahaweli Ganga) | 0.70 | 🟢 Normal | -0.026 |  |
| 2026-12-11 09:08:23 | Thalgahagoda (Nilwala Ganga) | 1.05 | 🟢 Normal | 0.000 |  |
| 2026-12-11 09:07:26 | Holombuwa (Kelani Ganga) | 0.94 | 🟢 Normal | 0.000 |  |
| 2026-12-11 09:06:04 | Panadugama (Nilwala Ganga) | 3.65 | 🟢 Normal | -0.019 |  |
| 2026-12-11 09:05:35 | Baddegama (Gin Ganga) | 1.33 | 🟢 Normal | -0.020 |  |
| 2026-12-11 09:05:24 | Thanamalwila (Kirindi Oya) | 1.22 | 🟢 Normal | -0.039 |  |
| 2026-12-11 09:05:06 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.24 | 🟢 Normal | -0.058 |  |
| 2026-12-11 09:04:20 | Glencourse (Kelani Ganga) | 10.06 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-11 09:04:07 | Urawa (Nilwala Ganga) | 0.82 | 🟢 Normal | 0.000 |  |
| 2026-12-11 09:04:07 | Badalgama (Maha Oya) | 3.27 | 🟢 Normal | -0.021 |  |
| 2026-12-11 09:03:45 | Katharagama (Menik Ganga) | 1.47 | 🟢 Normal | -0.010 |  |
| 2026-12-11 09:03:40 | Dunamale (Aththanagalu Oya) | 1.54 | 🟢 Normal | -0.010 |  |
| 2026-12-11 09:03:34 | Siyambalanduwa (Heda Oya) | 1.23 | 🟢 Normal | 0.000 |  |
| 2026-12-11 09:03:25 | Hanwella (Kelani Ganga) | 1.81 | 🟢 Normal | -0.020 |  |
| 2026-12-11 09:03:23 | Moragaswewa (Deduru Oya) | 3.46 | 🟢 Normal | -0.038 |  |
| 2026-12-11 09:03:12 | Kithulgala (Kelani Ganga) | 1.58 | 🟢 Normal | -0.079 |  |
| 2026-12-11 09:03:11 | Thaldena (Mahaweli Ganga) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-11 09:02:50 | Kuda Oya (Kirindi Oya) | 1.67 | 🟢 Normal | -0.011 |  |
| 2026-12-11 09:02:37 | Nakkala (Kumbukkan Oya) | 1.74 | 🟢 Normal | 0.000 |  |
| 2026-12-11 09:02:36 | Thanthirimale (Malwathu Oya) | 7.20 | 🟠 Minor Flood | 0.000 |  |
| 2026-12-11 09:02:33 | Nawalapitiya (Mahaweli Ganga) | 1.29 | 🟢 Normal | -0.010 |  |
| 2026-12-11 09:02:12 | Deraniyagala (Kelani Ganga) | 0.61 | 🟢 Normal | 0.000 |  |
| 2026-12-11 09:02:10 | Norwood (Kelani Ganga) | 0.85 | 🟢 Normal | 0.000 |  |
| 2026-12-11 09:02:09 | Thawalama (Gin Ganga) | 1.59 | 🟢 Normal | 0.022 | 🔺 Rising |
| 2026-12-11 09:02:08 | Putupaula (Kalu Ganga) | 0.48 | 🟢 Normal | -0.125 |  |
| 2026-12-11 09:02:07 | Wellawaya (Kirindi Oya) | 1.11 | 🟢 Normal | 0.000 |  |
| 2026-12-11 09:01:56 | Giriulla (Maha Oya) | 2.13 | 🟢 Normal | 0.000 |  |
| 2026-12-11 09:01:47 | Yaka Wewa (Ma Oya) | 0.59 | 🟢 Normal | 0.000 |  |
| 2026-12-11 09:01:28 | Peradeniya (Mahaweli Ganga) | 2.99 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-11 09:01:16 | Nagalagam Street (Kelani Ganga) | 0.24 | 🟢 Normal | -0.094 |  |
| 2026-12-11 09:01:11 | Manampitiya (Mahaweli Ganga) | 4.11 | 🟡 Alert | 0.000 |  |
| 2026-12-11 09:01:03 | Pitabeddara (Nilwala Ganga) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-11 09:00:22 | Moraketiya (Walawe Ganga) | 1.72 | 🟢 Normal | -0.010 |  |
| 2026-12-11 09:00:15 | Horowpothana (Yan Oya) | 2.95 | 🟢 Normal | -0.039 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-11 09:02:36 | Thanthirimale (Malwathu Oya) | 7.20 | 🟠 Minor Flood | 0.000 |  |
| 2026-12-11 09:01:11 | Manampitiya (Mahaweli Ganga) | 4.11 | 🟡 Alert | 0.000 |  |
| 2026-12-11 09:02:09 | Thawalama (Gin Ganga) | 1.59 | 🟢 Normal | 0.022 | 🔺 Rising |
| 2026-12-11 09:04:20 | Glencourse (Kelani Ganga) | 10.06 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-11 09:01:28 | Peradeniya (Mahaweli Ganga) | 2.99 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-11 09:02:07 | Wellawaya (Kirindi Oya) | 1.11 | 🟢 Normal | 0.000 |  |
| 2026-12-11 09:02:37 | Nakkala (Kumbukkan Oya) | 1.74 | 🟢 Normal | 0.000 |  |
| 2026-12-11 09:01:47 | Yaka Wewa (Ma Oya) | 0.59 | 🟢 Normal | 0.000 |  |
| 2026-12-11 09:01:56 | Giriulla (Maha Oya) | 2.13 | 🟢 Normal | 0.000 |  |
| 2026-12-11 09:01:03 | Pitabeddara (Nilwala Ganga) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-11 09:02:10 | Norwood (Kelani Ganga) | 0.85 | 🟢 Normal | 0.000 |  |
| 2026-12-11 09:02:12 | Deraniyagala (Kelani Ganga) | 0.61 | 🟢 Normal | 0.000 |  |
| 2026-12-11 09:03:34 | Siyambalanduwa (Heda Oya) | 1.23 | 🟢 Normal | 0.000 |  |
| 2026-12-11 09:03:11 | Thaldena (Mahaweli Ganga) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-11 09:07:26 | Holombuwa (Kelani Ganga) | 0.94 | 🟢 Normal | 0.000 |  |
| 2026-12-11 09:04:07 | Urawa (Nilwala Ganga) | 0.82 | 🟢 Normal | 0.000 |  |
| 2026-12-11 09:08:23 | Thalgahagoda (Nilwala Ganga) | 1.05 | 🟢 Normal | 0.000 |  |
| 2026-12-11 09:18:27 | Padiyathalawa (Maduru Oya) | 1.38 | 🟢 Normal | -0.008 |  |
| 2026-12-11 09:17:42 | Ellagawa (Kalu Ganga) | 5.10 | 🟢 Normal | -0.009 |  |
| 2026-12-11 09:08:51 | Galgamuwa (Mee Oya) | 1.99 | 🟢 Normal | -0.010 |  |
| 2026-12-11 09:00:22 | Moraketiya (Walawe Ganga) | 1.72 | 🟢 Normal | -0.010 |  |
| 2026-12-11 09:03:40 | Dunamale (Aththanagalu Oya) | 1.54 | 🟢 Normal | -0.010 |  |
| 2026-12-11 09:02:33 | Nawalapitiya (Mahaweli Ganga) | 1.29 | 🟢 Normal | -0.010 |  |
| 2026-12-11 09:03:45 | Katharagama (Menik Ganga) | 1.47 | 🟢 Normal | -0.010 |  |
| 2026-12-11 09:02:50 | Kuda Oya (Kirindi Oya) | 1.67 | 🟢 Normal | -0.011 |  |
| 2026-12-11 09:20:33 | Magura (Kalu Ganga) | 1.51 | 🟢 Normal | -0.017 |  |
| 2026-12-11 09:11:14 | Rathnapura (Kalu Ganga) | 1.53 | 🟢 Normal | -0.017 |  |
| 2026-12-11 09:06:04 | Panadugama (Nilwala Ganga) | 3.65 | 🟢 Normal | -0.019 |  |
| 2026-12-11 09:05:35 | Baddegama (Gin Ganga) | 1.33 | 🟢 Normal | -0.020 |  |
| 2026-12-11 09:03:25 | Hanwella (Kelani Ganga) | 1.81 | 🟢 Normal | -0.020 |  |
| 2026-12-11 09:04:07 | Badalgama (Maha Oya) | 3.27 | 🟢 Normal | -0.021 |  |
| 2026-12-11 09:08:28 | Weraganthota (Mahaweli Ganga) | 0.70 | 🟢 Normal | -0.026 |  |
| 2026-12-11 09:03:23 | Moragaswewa (Deduru Oya) | 3.46 | 🟢 Normal | -0.038 |  |
| 2026-12-11 09:05:24 | Thanamalwila (Kirindi Oya) | 1.22 | 🟢 Normal | -0.039 |  |
| 2026-12-11 09:00:15 | Horowpothana (Yan Oya) | 2.95 | 🟢 Normal | -0.039 |  |
| 2026-12-11 09:05:06 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.24 | 🟢 Normal | -0.058 |  |
| 2026-12-11 09:03:12 | Kithulgala (Kelani Ganga) | 1.58 | 🟢 Normal | -0.079 |  |
| 2026-12-11 09:01:16 | Nagalagam Street (Kelani Ganga) | 0.24 | 🟢 Normal | -0.094 |  |
| 2026-12-11 09:02:08 | Putupaula (Kalu Ganga) | 0.48 | 🟢 Normal | -0.125 |  |

## River Water Level Charts by Station

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)