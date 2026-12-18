# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--18_19:25:15-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **346,145 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **38** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-18 19:25:15 | Thaldena (Mahaweli Ganga) | 0.73 | 🟢 Normal | 0.014 | 🔺 Rising |
| 2026-12-18 19:21:38 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.28 | 🟢 Normal | -0.017 |  |
| 2026-12-18 19:18:41 | Norwood (Kelani Ganga) | 0.75 | 🟢 Normal | 0.000 |  |
| 2026-12-18 19:18:32 | Thalgahagoda (Nilwala Ganga) | 0.38 | 🟢 Normal | 0.000 |  |
| 2026-12-18 19:17:04 | Baddegama (Gin Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-18 19:13:25 | Thawalama (Gin Ganga) | 1.50 | 🟢 Normal | 0.000 |  |
| 2026-12-18 19:13:14 | Padiyathalawa (Maduru Oya) | 1.50 | 🟢 Normal | -0.109 |  |
| 2026-12-18 19:12:56 | Norwood (Kelani Ganga) | 0.75 | 🟢 Normal | 0.000 |  |
| 2026-12-18 19:10:02 | Nagalagam Street (Kelani Ganga) | 0.49 | 🟢 Normal | 0.067 | 🔺 Rising |
| 2026-12-18 19:09:33 | Kithulgala (Kelani Ganga) | 1.97 | 🟢 Normal | 0.236 | 🔺 Rising |
| 2026-12-18 19:08:56 | Thawalama (Gin Ganga) | 1.50 | 🟢 Normal | 0.000 |  |
| 2026-12-18 19:07:49 | Glencourse (Kelani Ganga) | 9.77 | 🟢 Normal | 0.000 |  |
| 2026-12-18 19:07:35 | Holombuwa (Kelani Ganga) | 0.66 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-18 19:06:17 | Panadugama (Nilwala Ganga) | 3.09 | 🟢 Normal | 0.000 |  |
| 2026-12-18 19:05:54 | Rathnapura (Kalu Ganga) | 1.33 | 🟢 Normal | 0.000 |  |
| 2026-12-18 19:05:30 | Magura (Kalu Ganga) | 1.34 | 🟢 Normal | -0.011 |  |
| 2026-12-18 19:05:11 | Manampitiya (Mahaweli Ganga) | 2.31 | 🟢 Normal | 0.000 |  |
| 2026-12-18 19:05:03 | Deraniyagala (Kelani Ganga) | 0.63 | 🟢 Normal | 0.000 |  |
| 2026-12-18 19:04:35 | Urawa (Nilwala Ganga) | 0.84 | 🟢 Normal | 0.001 |  |
| 2026-12-18 19:04:31 | Nawalapitiya (Mahaweli Ganga) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-18 19:04:27 | Badalgama (Maha Oya) | 2.68 | 🟢 Normal | 0.000 |  |
| 2026-12-18 19:04:26 | Katharagama (Menik Ganga) | 0.41 | 🟢 Normal | 0.000 |  |
| 2026-12-18 19:03:48 | Pitabeddara (Nilwala Ganga) | 0.97 | 🟢 Normal | 0.000 |  |
| 2026-12-18 19:03:47 | Dunamale (Aththanagalu Oya) | 1.22 | 🟢 Normal | -0.010 |  |
| 2026-12-18 19:03:33 | Giriulla (Maha Oya) | 1.43 | 🟢 Normal | -0.020 |  |
| 2026-12-18 19:03:25 | Horowpothana (Yan Oya) | 2.27 | 🟢 Normal | -0.010 |  |
| 2026-12-18 19:03:16 | Putupaula (Kalu Ganga) | 0.54 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-18 19:02:47 | Peradeniya (Mahaweli Ganga) | 2.76 | 🟢 Normal | 0.062 | 🔺 Rising |
| 2026-12-18 19:02:36 | Siyambalanduwa (Heda Oya) | 0.95 | 🟢 Normal | -0.030 |  |
| 2026-12-18 19:02:25 | Kuda Oya (Kirindi Oya) | 1.50 | 🟢 Normal | 0.000 |  |
| 2026-12-18 19:02:15 | Hanwella (Kelani Ganga) | 1.53 | 🟢 Normal | -0.020 |  |
| 2026-12-18 19:01:54 | Thanamalwila (Kirindi Oya) | 1.05 | 🟢 Normal | 0.000 |  |
| 2026-12-18 19:01:53 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-18 19:01:42 | Moraketiya (Walawe Ganga) | 1.69 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-18 19:01:38 | Ellagawa (Kalu Ganga) | 4.91 | 🟢 Normal | 0.000 |  |
| 2026-12-18 19:01:32 | Moragaswewa (Deduru Oya) | 1.09 | 🟢 Normal | -0.010 |  |
| 2026-12-18 19:01:28 | Wellawaya (Kirindi Oya) | 1.01 | 🟢 Normal | 0.000 |  |
| 2026-12-18 19:00:18 | Nakkala (Kumbukkan Oya) | 1.18 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-18 19:09:33 | Kithulgala (Kelani Ganga) | 1.97 | 🟢 Normal | 0.236 | 🔺 Rising |
| 2026-12-18 19:10:02 | Nagalagam Street (Kelani Ganga) | 0.49 | 🟢 Normal | 0.067 | 🔺 Rising |
| 2026-12-18 19:02:47 | Peradeniya (Mahaweli Ganga) | 2.76 | 🟢 Normal | 0.062 | 🔺 Rising |
| 2026-12-18 18:01:35 | Weraganthota (Mahaweli Ganga) | -1.08 | 🟢 Normal | 0.061 | 🔺 Rising |
| 2026-12-18 19:03:16 | Putupaula (Kalu Ganga) | 0.54 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-18 19:01:42 | Moraketiya (Walawe Ganga) | 1.69 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-18 19:07:35 | Holombuwa (Kelani Ganga) | 0.66 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-18 19:25:15 | Thaldena (Mahaweli Ganga) | 0.73 | 🟢 Normal | 0.014 | 🔺 Rising |
| 2026-12-18 19:04:35 | Urawa (Nilwala Ganga) | 0.84 | 🟢 Normal | 0.001 |  |
| 2026-12-18 19:01:28 | Wellawaya (Kirindi Oya) | 1.01 | 🟢 Normal | 0.000 |  |
| 2026-12-18 19:00:18 | Nakkala (Kumbukkan Oya) | 1.18 | 🟢 Normal | 0.000 |  |
| 2026-12-18 19:04:31 | Nawalapitiya (Mahaweli Ganga) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-18 19:01:53 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-18 18:05:14 | Galgamuwa (Mee Oya) | 0.37 | 🟢 Normal | 0.000 |  |
| 2026-12-18 19:03:48 | Pitabeddara (Nilwala Ganga) | 0.97 | 🟢 Normal | 0.000 |  |
| 2026-12-18 19:18:41 | Norwood (Kelani Ganga) | 0.75 | 🟢 Normal | 0.000 |  |
| 2026-12-18 19:05:03 | Deraniyagala (Kelani Ganga) | 0.63 | 🟢 Normal | 0.000 |  |
| 2026-12-18 19:01:38 | Ellagawa (Kalu Ganga) | 4.91 | 🟢 Normal | 0.000 |  |
| 2026-12-18 19:17:04 | Baddegama (Gin Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-18 19:06:17 | Panadugama (Nilwala Ganga) | 3.09 | 🟢 Normal | 0.000 |  |
| 2026-12-18 19:07:49 | Glencourse (Kelani Ganga) | 9.77 | 🟢 Normal | 0.000 |  |
| 2026-12-18 19:04:26 | Katharagama (Menik Ganga) | 0.41 | 🟢 Normal | 0.000 |  |
| 2026-12-18 19:04:27 | Badalgama (Maha Oya) | 2.68 | 🟢 Normal | 0.000 |  |
| 2026-12-18 19:05:11 | Manampitiya (Mahaweli Ganga) | 2.31 | 🟢 Normal | 0.000 |  |
| 2026-12-18 19:05:54 | Rathnapura (Kalu Ganga) | 1.33 | 🟢 Normal | 0.000 |  |
| 2026-12-18 19:13:25 | Thawalama (Gin Ganga) | 1.50 | 🟢 Normal | 0.000 |  |
| 2026-12-18 19:18:32 | Thalgahagoda (Nilwala Ganga) | 0.38 | 🟢 Normal | 0.000 |  |
| 2026-12-18 19:02:25 | Kuda Oya (Kirindi Oya) | 1.50 | 🟢 Normal | 0.000 |  |
| 2026-12-18 19:01:54 | Thanamalwila (Kirindi Oya) | 1.05 | 🟢 Normal | 0.000 |  |
| 2026-12-18 19:01:32 | Moragaswewa (Deduru Oya) | 1.09 | 🟢 Normal | -0.010 |  |
| 2026-12-18 18:02:23 | Thanthirimale (Malwathu Oya) | 2.07 | 🟢 Normal | -0.010 |  |
| 2026-12-18 19:03:25 | Horowpothana (Yan Oya) | 2.27 | 🟢 Normal | -0.010 |  |
| 2026-12-18 19:03:47 | Dunamale (Aththanagalu Oya) | 1.22 | 🟢 Normal | -0.010 |  |
| 2026-12-18 19:05:30 | Magura (Kalu Ganga) | 1.34 | 🟢 Normal | -0.011 |  |
| 2026-12-18 19:21:38 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.28 | 🟢 Normal | -0.017 |  |
| 2026-12-18 19:02:15 | Hanwella (Kelani Ganga) | 1.53 | 🟢 Normal | -0.020 |  |
| 2026-12-18 19:03:33 | Giriulla (Maha Oya) | 1.43 | 🟢 Normal | -0.020 |  |
| 2026-12-18 19:02:36 | Siyambalanduwa (Heda Oya) | 0.95 | 🟢 Normal | -0.030 |  |
| 2026-12-18 19:13:14 | Padiyathalawa (Maduru Oya) | 1.50 | 🟢 Normal | -0.109 |  |

## River Water Level Charts by Station

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)