# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--11--29_05:36:06-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **328,577 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Panadugama — Alert; 🟡 Kalawellawa (Millakanda) — Alert; 🟡 Moraketiya — Alert; 🟡 Dunamale — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **33** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-11-29 05:36:06 | Katharagama (Menik Ganga) | 0.38 | 🟢 Normal | 0.000 |  |
| 2026-11-29 05:32:50 | Urawa (Nilwala Ganga) | 1.15 | 🟢 Normal | -0.013 |  |
| 2026-11-29 05:26:16 | Dunamale (Aththanagalu Oya) | 3.58 | 🟡 Alert | -0.059 |  |
| 2026-11-29 05:25:25 | Deraniyagala (Kelani Ganga) | 1.06 | 🟢 Normal | -0.072 |  |
| 2026-11-29 05:22:39 | Magura (Kalu Ganga) | 3.56 | 🟢 Normal | -0.243 |  |
| 2026-11-29 05:07:21 | Rathnapura (Kalu Ganga) | 4.43 | 🟢 Normal | -0.068 |  |
| 2026-11-29 05:06:20 | Kuda Oya (Kirindi Oya) | 2.07 | 🟢 Normal | -0.010 |  |
| 2026-11-29 05:05:42 | Hanwella (Kelani Ganga) | 2.97 | 🟢 Normal | 0.038 | 🔺 Rising |
| 2026-11-29 05:05:41 | Pitabeddara (Nilwala Ganga) | 1.99 | 🟢 Normal | -0.028 |  |
| 2026-11-29 05:05:14 | Putupaula (Kalu Ganga) | 1.40 | 🟢 Normal | 0.138 | 🔺 Rising |
| 2026-11-29 05:03:34 | Nakkala (Kumbukkan Oya) | 0.98 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-11-29 05:03:24 | Siyambalanduwa (Heda Oya) | 0.74 | 🟢 Normal | 0.000 |  |
| 2026-11-29 05:03:17 | Giriulla (Maha Oya) | 1.95 | 🟢 Normal | -0.020 |  |
| 2026-11-29 05:03:17 | Glencourse (Kelani Ganga) | 11.21 | 🟢 Normal | -0.020 |  |
| 2026-11-29 05:03:06 | Norwood (Kelani Ganga) | 0.95 | 🟢 Normal | -0.010 |  |
| 2026-11-29 05:03:02 | Baddegama (Gin Ganga) | 2.62 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-11-29 05:03:01 | Badalgama (Maha Oya) | 3.22 | 🟢 Normal | -0.030 |  |
| 2026-11-29 05:02:52 | Thawalama (Gin Ganga) | 2.60 | 🟢 Normal | -0.131 |  |
| 2026-11-29 05:02:50 | Moraketiya (Walawe Ganga) | 3.05 | 🟡 Alert | -0.048 |  |
| 2026-11-29 05:02:49 | Nagalagam Street (Kelani Ganga) | 0.85 | 🟢 Normal | -0.034 |  |
| 2026-11-29 05:02:49 | Ellagawa (Kalu Ganga) | 6.63 | 🟢 Normal | 0.117 | 🔺 Rising |
| 2026-11-29 05:02:45 | Manampitiya (Mahaweli Ganga) | 1.60 | 🟢 Normal | -0.029 |  |
| 2026-11-29 05:02:23 | Moragaswewa (Deduru Oya) | 1.38 | 🟢 Normal | -0.137 |  |
| 2026-11-29 05:02:06 | Kithulgala (Kelani Ganga) | 1.65 | 🟢 Normal | 0.000 |  |
| 2026-11-29 05:02:01 | Thanamalwila (Kirindi Oya) | 1.82 | 🟢 Normal | -0.024 |  |
| 2026-11-29 05:01:45 | Horowpothana (Yan Oya) | 2.26 | 🟢 Normal | 0.000 |  |
| 2026-11-29 05:01:28 | Nawalapitiya (Mahaweli Ganga) | 1.27 | 🟢 Normal | -0.010 |  |
| 2026-11-29 05:01:25 | Panadugama (Nilwala Ganga) | 5.46 | 🟡 Alert | 0.000 |  |
| 2026-11-29 05:01:25 | Peradeniya (Mahaweli Ganga) | 2.46 | 🟢 Normal | 0.062 | 🔺 Rising |
| 2026-11-29 05:01:09 | Panadugama (Nilwala Ganga) | 5.46 | 🟡 Alert | 0.000 |  |
| 2026-11-29 05:00:34 | Thalgahagoda (Nilwala Ganga) | 1.24 | 🟢 Normal | 0.000 |  |
| 2026-11-29 05:00:18 | Wellawaya (Kirindi Oya) | 1.52 | 🟢 Normal | 0.000 |  |
| 2026-11-29 04:53:00 | Magura (Kalu Ganga) | 3.68 | 🟢 Normal | -0.243 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-11-29 05:01:25 | Panadugama (Nilwala Ganga) | 5.46 | 🟡 Alert | 0.000 |  |
| 2026-11-29 04:00:59 | Kalawellawa (Millakanda) (Kalu Ganga) | 5.06 | 🟡 Alert | 0.000 |  |
| 2026-11-29 05:02:50 | Moraketiya (Walawe Ganga) | 3.05 | 🟡 Alert | -0.048 |  |
| 2026-11-29 05:26:16 | Dunamale (Aththanagalu Oya) | 3.58 | 🟡 Alert | -0.059 |  |
| 2026-11-29 05:05:14 | Putupaula (Kalu Ganga) | 1.40 | 🟢 Normal | 0.138 | 🔺 Rising |
| 2026-11-29 05:02:49 | Ellagawa (Kalu Ganga) | 6.63 | 🟢 Normal | 0.117 | 🔺 Rising |
| 2026-11-29 05:01:25 | Peradeniya (Mahaweli Ganga) | 2.46 | 🟢 Normal | 0.062 | 🔺 Rising |
| 2026-11-29 05:05:42 | Hanwella (Kelani Ganga) | 2.97 | 🟢 Normal | 0.038 | 🔺 Rising |
| 2026-11-28 18:01:41 | Thanthirimale (Malwathu Oya) | 1.45 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-11-29 05:03:02 | Baddegama (Gin Ganga) | 2.62 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-11-29 05:03:34 | Nakkala (Kumbukkan Oya) | 0.98 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-11-29 05:02:06 | Kithulgala (Kelani Ganga) | 1.65 | 🟢 Normal | 0.000 |  |
| 2026-11-29 05:00:18 | Wellawaya (Kirindi Oya) | 1.52 | 🟢 Normal | 0.000 |  |
| 2026-11-28 23:07:22 | Yaka Wewa (Ma Oya) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-11-29 05:01:45 | Horowpothana (Yan Oya) | 2.26 | 🟢 Normal | 0.000 |  |
| 2026-11-29 04:02:26 | Padiyathalawa (Maduru Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-11-29 05:03:24 | Siyambalanduwa (Heda Oya) | 0.74 | 🟢 Normal | 0.000 |  |
| 2026-11-29 04:01:55 | Thaldena (Mahaweli Ganga) | 0.65 | 🟢 Normal | 0.000 |  |
| 2026-11-29 05:36:06 | Katharagama (Menik Ganga) | 0.38 | 🟢 Normal | 0.000 |  |
| 2026-11-29 05:00:34 | Thalgahagoda (Nilwala Ganga) | 1.24 | 🟢 Normal | 0.000 |  |
| 2026-11-29 05:06:20 | Kuda Oya (Kirindi Oya) | 2.07 | 🟢 Normal | -0.010 |  |
| 2026-11-29 05:03:06 | Norwood (Kelani Ganga) | 0.95 | 🟢 Normal | -0.010 |  |
| 2026-11-29 05:01:28 | Nawalapitiya (Mahaweli Ganga) | 1.27 | 🟢 Normal | -0.010 |  |
| 2026-11-29 05:32:50 | Urawa (Nilwala Ganga) | 1.15 | 🟢 Normal | -0.013 |  |
| 2026-11-29 05:03:17 | Giriulla (Maha Oya) | 1.95 | 🟢 Normal | -0.020 |  |
| 2026-11-29 05:03:17 | Glencourse (Kelani Ganga) | 11.21 | 🟢 Normal | -0.020 |  |
| 2026-11-29 05:02:01 | Thanamalwila (Kirindi Oya) | 1.82 | 🟢 Normal | -0.024 |  |
| 2026-11-29 05:05:41 | Pitabeddara (Nilwala Ganga) | 1.99 | 🟢 Normal | -0.028 |  |
| 2026-11-29 05:02:45 | Manampitiya (Mahaweli Ganga) | 1.60 | 🟢 Normal | -0.029 |  |
| 2026-11-28 18:03:25 | Galgamuwa (Mee Oya) | 0.32 | 🟢 Normal | -0.029 |  |
| 2026-11-29 05:03:01 | Badalgama (Maha Oya) | 3.22 | 🟢 Normal | -0.030 |  |
| 2026-11-28 18:03:29 | Weraganthota (Mahaweli Ganga) | -1.52 | 🟢 Normal | -0.030 |  |
| 2026-11-29 05:02:49 | Nagalagam Street (Kelani Ganga) | 0.85 | 🟢 Normal | -0.034 |  |
| 2026-11-29 05:07:21 | Rathnapura (Kalu Ganga) | 4.43 | 🟢 Normal | -0.068 |  |
| 2026-11-29 05:25:25 | Deraniyagala (Kelani Ganga) | 1.06 | 🟢 Normal | -0.072 |  |
| 2026-11-29 04:17:30 | Holombuwa (Kelani Ganga) | 1.00 | 🟢 Normal | -0.109 |  |
| 2026-11-29 05:02:52 | Thawalama (Gin Ganga) | 2.60 | 🟢 Normal | -0.131 |  |
| 2026-11-29 05:02:23 | Moragaswewa (Deduru Oya) | 1.38 | 🟢 Normal | -0.137 |  |
| 2026-11-29 05:22:39 | Magura (Kalu Ganga) | 3.56 | 🟢 Normal | -0.243 |  |

## River Water Level Charts by Station

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)