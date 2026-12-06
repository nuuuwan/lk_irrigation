# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--06_14:15:30-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **335,192 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Thalgahagoda — Alert; 🟡 Manampitiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **38** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-06 14:15:30 | Thalgahagoda (Nilwala Ganga) | 1.49 | 🟡 Alert | -0.014 |  |
| 2026-12-06 14:12:27 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.47 | 🟢 Normal | -0.043 |  |
| 2026-12-06 14:10:45 | Urawa (Nilwala Ganga) | 0.89 | 🟢 Normal | 0.000 |  |
| 2026-12-06 14:10:39 | Norwood (Kelani Ganga) | 1.08 | 🟢 Normal | 0.201 | 🔺 Rising |
| 2026-12-06 14:10:14 | Holombuwa (Kelani Ganga) | 0.76 | 🟢 Normal | -0.009 |  |
| 2026-12-06 14:10:10 | Horowpothana (Yan Oya) | 5.55 | 🟢 Normal | 0.094 | 🔺 Rising |
| 2026-12-06 14:09:55 | Magura (Kalu Ganga) | 2.06 | 🟢 Normal | -0.019 |  |
| 2026-12-06 14:09:13 | Peradeniya (Mahaweli Ganga) | 3.53 | 🟢 Normal | 0.865 | 🔺 Rising |
| 2026-12-06 14:08:49 | Kithulgala (Kelani Ganga) | 1.47 | 🟢 Normal | -0.010 |  |
| 2026-12-06 14:08:01 | Moraketiya (Walawe Ganga) | 1.73 | 🟢 Normal | 0.000 |  |
| 2026-12-06 14:07:46 | Baddegama (Gin Ganga) | 2.17 | 🟢 Normal | -0.049 |  |
| 2026-12-06 14:06:12 | Thawalama (Gin Ganga) | 1.92 | 🟢 Normal | 0.000 |  |
| 2026-12-06 14:06:11 | Urawa (Nilwala Ganga) | 0.89 | 🟢 Normal | 0.000 |  |
| 2026-12-06 14:06:11 | Nagalagam Street (Kelani Ganga) | 0.52 | 🟢 Normal | -0.044 |  |
| 2026-12-06 14:06:09 | Weraganthota (Mahaweli Ganga) | 0.41 | 🟢 Normal | -0.056 |  |
| 2026-12-06 14:05:25 | Badalgama (Maha Oya) | 3.03 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-06 14:05:19 | Manampitiya (Mahaweli Ganga) | 4.19 | 🟡 Alert | -0.041 |  |
| 2026-12-06 14:04:59 | Thanamalwila (Kirindi Oya) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-06 14:04:58 | Glencourse (Kelani Ganga) | 9.87 | 🟢 Normal | 0.017 | 🔺 Rising |
| 2026-12-06 14:04:56 | Thaldena (Mahaweli Ganga) | 1.08 | 🟢 Normal | 0.094 | 🔺 Rising |
| 2026-12-06 14:04:54 | Pitabeddara (Nilwala Ganga) | 1.40 | 🟢 Normal | 0.000 |  |
| 2026-12-06 14:04:50 | Padiyathalawa (Maduru Oya) | 3.00 | 🟢 Normal | 0.203 | 🔺 Rising |
| 2026-12-06 14:04:49 | Giriulla (Maha Oya) | 1.89 | 🟢 Normal | -0.010 |  |
| 2026-12-06 14:04:48 | Ellagawa (Kalu Ganga) | 5.10 | 🟢 Normal | -0.019 |  |
| 2026-12-06 14:04:35 | Panadugama (Nilwala Ganga) | 4.53 | 🟢 Normal | -0.030 |  |
| 2026-12-06 14:04:20 | Dunamale (Aththanagalu Oya) | 1.90 | 🟢 Normal | 0.000 |  |
| 2026-12-06 14:03:56 | Wellawaya (Kirindi Oya) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-06 14:03:46 | Katharagama (Menik Ganga) | -0.04 | 🟢 Normal | 0.000 |  |
| 2026-12-06 14:03:40 | Nawalapitiya (Mahaweli Ganga) | 1.18 | 🟢 Normal | -0.010 |  |
| 2026-12-06 14:03:17 | Putupaula (Kalu Ganga) | 0.90 | 🟢 Normal | 0.071 | 🔺 Rising |
| 2026-12-06 14:03:15 | Hanwella (Kelani Ganga) | 1.62 | 🟢 Normal | -0.010 |  |
| 2026-12-06 14:02:34 | Siyambalanduwa (Heda Oya) | 0.99 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-06 14:02:33 | Deraniyagala (Kelani Ganga) | 0.60 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-06 14:02:25 | Nakkala (Kumbukkan Oya) | 1.46 | 🟢 Normal | 0.000 |  |
| 2026-12-06 14:01:49 | Rathnapura (Kalu Ganga) | 1.53 | 🟢 Normal | -0.026 |  |
| 2026-12-06 14:01:26 | Yaka Wewa (Ma Oya) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-06 14:00:43 | Thanthirimale (Malwathu Oya) | 2.06 | 🟢 Normal | 0.000 |  |
| 2026-12-06 14:00:37 | Kuda Oya (Kirindi Oya) | 1.51 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-06 14:15:30 | Thalgahagoda (Nilwala Ganga) | 1.49 | 🟡 Alert | -0.014 |  |
| 2026-12-06 14:05:19 | Manampitiya (Mahaweli Ganga) | 4.19 | 🟡 Alert | -0.041 |  |
| 2026-12-06 14:09:13 | Peradeniya (Mahaweli Ganga) | 3.53 | 🟢 Normal | 0.865 | 🔺 Rising |
| 2026-12-06 14:04:50 | Padiyathalawa (Maduru Oya) | 3.00 | 🟢 Normal | 0.203 | 🔺 Rising |
| 2026-12-06 14:10:39 | Norwood (Kelani Ganga) | 1.08 | 🟢 Normal | 0.201 | 🔺 Rising |
| 2026-12-06 14:10:10 | Horowpothana (Yan Oya) | 5.55 | 🟢 Normal | 0.094 | 🔺 Rising |
| 2026-12-06 14:04:56 | Thaldena (Mahaweli Ganga) | 1.08 | 🟢 Normal | 0.094 | 🔺 Rising |
| 2026-12-06 14:03:17 | Putupaula (Kalu Ganga) | 0.90 | 🟢 Normal | 0.071 | 🔺 Rising |
| 2026-12-06 14:02:34 | Siyambalanduwa (Heda Oya) | 0.99 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-06 14:05:25 | Badalgama (Maha Oya) | 3.03 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-06 14:04:58 | Glencourse (Kelani Ganga) | 9.87 | 🟢 Normal | 0.017 | 🔺 Rising |
| 2026-12-06 12:02:52 | Galgamuwa (Mee Oya) | 0.73 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-06 14:02:33 | Deraniyagala (Kelani Ganga) | 0.60 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-06 14:03:56 | Wellawaya (Kirindi Oya) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-06 14:02:25 | Nakkala (Kumbukkan Oya) | 1.46 | 🟢 Normal | 0.000 |  |
| 2026-12-06 13:14:28 | Moragaswewa (Deduru Oya) | 4.41 | 🟢 Normal | 0.000 |  |
| 2026-12-06 14:01:26 | Yaka Wewa (Ma Oya) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-06 14:04:54 | Pitabeddara (Nilwala Ganga) | 1.40 | 🟢 Normal | 0.000 |  |
| 2026-12-06 14:08:01 | Moraketiya (Walawe Ganga) | 1.73 | 🟢 Normal | 0.000 |  |
| 2026-12-06 14:04:20 | Dunamale (Aththanagalu Oya) | 1.90 | 🟢 Normal | 0.000 |  |
| 2026-12-06 14:03:46 | Katharagama (Menik Ganga) | -0.04 | 🟢 Normal | 0.000 |  |
| 2026-12-06 14:00:43 | Thanthirimale (Malwathu Oya) | 2.06 | 🟢 Normal | 0.000 |  |
| 2026-12-06 14:06:12 | Thawalama (Gin Ganga) | 1.92 | 🟢 Normal | 0.000 |  |
| 2026-12-06 14:10:45 | Urawa (Nilwala Ganga) | 0.89 | 🟢 Normal | 0.000 |  |
| 2026-12-06 14:00:37 | Kuda Oya (Kirindi Oya) | 1.51 | 🟢 Normal | 0.000 |  |
| 2026-12-06 14:04:59 | Thanamalwila (Kirindi Oya) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-06 14:10:14 | Holombuwa (Kelani Ganga) | 0.76 | 🟢 Normal | -0.009 |  |
| 2026-12-06 14:08:49 | Kithulgala (Kelani Ganga) | 1.47 | 🟢 Normal | -0.010 |  |
| 2026-12-06 14:04:49 | Giriulla (Maha Oya) | 1.89 | 🟢 Normal | -0.010 |  |
| 2026-12-06 14:03:40 | Nawalapitiya (Mahaweli Ganga) | 1.18 | 🟢 Normal | -0.010 |  |
| 2026-12-06 14:03:15 | Hanwella (Kelani Ganga) | 1.62 | 🟢 Normal | -0.010 |  |
| 2026-12-06 14:04:48 | Ellagawa (Kalu Ganga) | 5.10 | 🟢 Normal | -0.019 |  |
| 2026-12-06 14:09:55 | Magura (Kalu Ganga) | 2.06 | 🟢 Normal | -0.019 |  |
| 2026-12-06 14:01:49 | Rathnapura (Kalu Ganga) | 1.53 | 🟢 Normal | -0.026 |  |
| 2026-12-06 14:04:35 | Panadugama (Nilwala Ganga) | 4.53 | 🟢 Normal | -0.030 |  |
| 2026-12-06 14:12:27 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.47 | 🟢 Normal | -0.043 |  |
| 2026-12-06 14:06:11 | Nagalagam Street (Kelani Ganga) | 0.52 | 🟢 Normal | -0.044 |  |
| 2026-12-06 14:07:46 | Baddegama (Gin Ganga) | 2.17 | 🟢 Normal | -0.049 |  |
| 2026-12-06 14:06:09 | Weraganthota (Mahaweli Ganga) | 0.41 | 🟢 Normal | -0.056 |  |

## River Water Level Charts by Station

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)