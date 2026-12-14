# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--14_17:05:08-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **342,463 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Manampitiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **21** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-14 17:05:08 | Moraketiya (Walawe Ganga) | 1.75 | 🟢 Normal | 0.048 | 🔺 Rising |
| 2026-12-14 17:04:57 | Norwood (Kelani Ganga) | 0.83 | 🟢 Normal | 0.000 |  |
| 2026-12-14 17:04:33 | Hanwella (Kelani Ganga) | 1.79 | 🟢 Normal | -0.029 |  |
| 2026-12-14 17:03:59 | Manampitiya (Mahaweli Ganga) | 3.45 | 🟡 Alert | 0.000 |  |
| 2026-12-14 17:03:16 | Katharagama (Menik Ganga) | -0.06 | 🟢 Normal | 0.000 |  |
| 2026-12-14 17:02:51 | Magura (Kalu Ganga) | 1.78 | 🟢 Normal | 0.205 | 🔺 Rising |
| 2026-12-14 17:02:49 | Siyambalanduwa (Heda Oya) | 1.48 | 🟢 Normal | 0.325 | 🔺 Rising |
| 2026-12-14 17:02:48 | Ellagawa (Kalu Ganga) | 5.28 | 🟢 Normal | -0.041 |  |
| 2026-12-14 17:02:43 | Pitabeddara (Nilwala Ganga) | 1.02 | 🟢 Normal | 0.028 | 🔺 Rising |
| 2026-12-14 17:02:37 | Deraniyagala (Kelani Ganga) | 0.55 | 🟢 Normal | -0.040 |  |
| 2026-12-14 17:02:25 | Giriulla (Maha Oya) | 1.99 | 🟢 Normal | -0.042 |  |
| 2026-12-14 17:02:24 | Weraganthota (Mahaweli Ganga) | -0.80 | 🟢 Normal | 0.000 |  |
| 2026-12-14 17:02:11 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.91 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-14 17:02:08 | Thanamalwila (Kirindi Oya) | 0.95 | 🟢 Normal | -0.010 |  |
| 2026-12-14 17:02:05 | Wellawaya (Kirindi Oya) | 0.89 | 🟢 Normal | 0.000 |  |
| 2026-12-14 17:01:41 | Nawalapitiya (Mahaweli Ganga) | 1.26 | 🟢 Normal | 0.000 |  |
| 2026-12-14 17:01:20 | Nagalagam Street (Kelani Ganga) | 0.64 | 🟢 Normal | 0.061 | 🔺 Rising |
| 2026-12-14 17:01:09 | Thanthirimale (Malwathu Oya) | 2.50 | 🟢 Normal | -0.011 |  |
| 2026-12-14 17:00:47 | Kuda Oya (Kirindi Oya) | 1.49 | 🟢 Normal | 0.000 |  |
| 2026-12-14 17:00:07 | Nakkala (Kumbukkan Oya) | 1.47 | 🟢 Normal | 0.000 |  |
| 2026-12-14 16:35:51 | Thalgahagoda (Nilwala Ganga) | 0.56 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-14 17:03:59 | Manampitiya (Mahaweli Ganga) | 3.45 | 🟡 Alert | 0.000 |  |
| 2026-12-14 17:02:49 | Siyambalanduwa (Heda Oya) | 1.48 | 🟢 Normal | 0.325 | 🔺 Rising |
| 2026-12-14 17:02:51 | Magura (Kalu Ganga) | 1.78 | 🟢 Normal | 0.205 | 🔺 Rising |
| 2026-12-14 17:01:20 | Nagalagam Street (Kelani Ganga) | 0.64 | 🟢 Normal | 0.061 | 🔺 Rising |
| 2026-12-14 17:05:08 | Moraketiya (Walawe Ganga) | 1.75 | 🟢 Normal | 0.048 | 🔺 Rising |
| 2026-12-14 16:04:06 | Putupaula (Kalu Ganga) | 0.76 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-14 17:02:43 | Pitabeddara (Nilwala Ganga) | 1.02 | 🟢 Normal | 0.028 | 🔺 Rising |
| 2026-12-14 16:07:23 | Horowpothana (Yan Oya) | 2.42 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-14 16:04:25 | Galgamuwa (Mee Oya) | 1.10 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-14 17:02:11 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.91 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-14 16:02:36 | Thaldena (Mahaweli Ganga) | 0.95 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-14 16:12:53 | Thawalama (Gin Ganga) | 1.59 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-14 17:02:24 | Weraganthota (Mahaweli Ganga) | -0.80 | 🟢 Normal | 0.000 |  |
| 2026-12-14 17:02:05 | Wellawaya (Kirindi Oya) | 0.89 | 🟢 Normal | 0.000 |  |
| 2026-12-14 17:00:07 | Nakkala (Kumbukkan Oya) | 1.47 | 🟢 Normal | 0.000 |  |
| 2026-12-14 17:01:41 | Nawalapitiya (Mahaweli Ganga) | 1.26 | 🟢 Normal | 0.000 |  |
| 2026-12-14 16:05:17 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-14 17:04:57 | Norwood (Kelani Ganga) | 0.83 | 🟢 Normal | 0.000 |  |
| 2026-12-14 16:09:14 | Dunamale (Aththanagalu Oya) | 1.26 | 🟢 Normal | 0.000 |  |
| 2026-12-14 17:03:16 | Katharagama (Menik Ganga) | -0.06 | 🟢 Normal | 0.000 |  |
| 2026-12-14 16:04:57 | Holombuwa (Kelani Ganga) | 0.72 | 🟢 Normal | 0.000 |  |
| 2026-12-14 16:17:01 | Urawa (Nilwala Ganga) | 0.81 | 🟢 Normal | 0.000 |  |
| 2026-12-14 16:35:51 | Thalgahagoda (Nilwala Ganga) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-14 17:00:47 | Kuda Oya (Kirindi Oya) | 1.49 | 🟢 Normal | 0.000 |  |
| 2026-12-14 16:06:35 | Baddegama (Gin Ganga) | 1.19 | 🟢 Normal | -0.010 |  |
| 2026-12-14 17:02:08 | Thanamalwila (Kirindi Oya) | 0.95 | 🟢 Normal | -0.010 |  |
| 2026-12-14 17:01:09 | Thanthirimale (Malwathu Oya) | 2.50 | 🟢 Normal | -0.011 |  |
| 2026-12-14 16:15:01 | Rathnapura (Kalu Ganga) | 1.63 | 🟢 Normal | -0.018 |  |
| 2026-12-14 16:08:19 | Peradeniya (Mahaweli Ganga) | 3.33 | 🟢 Normal | -0.019 |  |
| 2026-12-14 16:03:13 | Badalgama (Maha Oya) | 3.28 | 🟢 Normal | -0.020 |  |
| 2026-12-14 16:01:56 | Moragaswewa (Deduru Oya) | 4.04 | 🟢 Normal | -0.020 |  |
| 2026-12-14 16:13:42 | Panadugama (Nilwala Ganga) | 3.38 | 🟢 Normal | -0.023 |  |
| 2026-12-14 16:04:43 | Glencourse (Kelani Ganga) | 9.93 | 🟢 Normal | -0.029 |  |
| 2026-12-14 17:04:33 | Hanwella (Kelani Ganga) | 1.79 | 🟢 Normal | -0.029 |  |
| 2026-12-14 17:02:37 | Deraniyagala (Kelani Ganga) | 0.55 | 🟢 Normal | -0.040 |  |
| 2026-12-14 17:02:48 | Ellagawa (Kalu Ganga) | 5.28 | 🟢 Normal | -0.041 |  |
| 2026-12-14 17:02:25 | Giriulla (Maha Oya) | 1.99 | 🟢 Normal | -0.042 |  |
| 2026-12-14 16:02:04 | Padiyathalawa (Maduru Oya) | 1.30 | 🟢 Normal | -0.055 |  |
| 2026-12-14 16:03:43 | Kithulgala (Kelani Ganga) | 1.48 | 🟢 Normal | -0.266 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)