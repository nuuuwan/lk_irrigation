# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--11--29_05:03:24-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **328,566 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Panadugama — Alert; 🟡 Dunamale — Alert; 🟡 Kalawellawa (Millakanda) — Alert; 🟡 Moraketiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **25** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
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
| 2026-11-29 04:53:00 | Magura (Kalu Ganga) | 3.68 | 🟢 Normal | -0.415 |  |
| 2026-11-29 04:48:23 | Urawa (Nilwala Ganga) | 1.16 | 🟢 Normal | -0.011 |  |
| 2026-11-29 04:37:06 | Magura (Kalu Ganga) | 3.79 | 🟢 Normal | -0.415 |  |
| 2026-11-29 04:30:01 | Siyambalanduwa (Heda Oya) | 0.74 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-11-29 05:01:25 | Panadugama (Nilwala Ganga) | 5.46 | 🟡 Alert | 0.000 |  |
| 2026-11-29 04:05:34 | Dunamale (Aththanagalu Oya) | 3.66 | 🟡 Alert | 0.000 |  |
| 2026-11-29 04:00:59 | Kalawellawa (Millakanda) (Kalu Ganga) | 5.06 | 🟡 Alert | 0.000 |  |
| 2026-11-29 05:02:50 | Moraketiya (Walawe Ganga) | 3.05 | 🟡 Alert | -0.048 |  |
| 2026-11-29 05:02:49 | Ellagawa (Kalu Ganga) | 6.63 | 🟢 Normal | 0.117 | 🔺 Rising |
| 2026-11-29 05:01:25 | Peradeniya (Mahaweli Ganga) | 2.46 | 🟢 Normal | 0.062 | 🔺 Rising |
| 2026-11-29 04:03:00 | Hanwella (Kelani Ganga) | 2.93 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-11-28 18:01:41 | Thanthirimale (Malwathu Oya) | 1.45 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-11-29 05:03:02 | Baddegama (Gin Ganga) | 2.62 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-11-29 05:02:06 | Kithulgala (Kelani Ganga) | 1.65 | 🟢 Normal | 0.000 |  |
| 2026-11-29 05:00:18 | Wellawaya (Kirindi Oya) | 1.52 | 🟢 Normal | 0.000 |  |
| 2026-11-29 04:01:09 | Nakkala (Kumbukkan Oya) | 0.97 | 🟢 Normal | 0.000 |  |
| 2026-11-28 23:07:22 | Yaka Wewa (Ma Oya) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-11-29 05:01:45 | Horowpothana (Yan Oya) | 2.26 | 🟢 Normal | 0.000 |  |
| 2026-11-29 04:02:26 | Padiyathalawa (Maduru Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-11-29 05:03:24 | Siyambalanduwa (Heda Oya) | 0.74 | 🟢 Normal | 0.000 |  |
| 2026-11-29 04:01:55 | Thaldena (Mahaweli Ganga) | 0.65 | 🟢 Normal | 0.000 |  |
| 2026-11-29 04:05:52 | Katharagama (Menik Ganga) | 0.38 | 🟢 Normal | 0.000 |  |
| 2026-11-29 05:00:34 | Thalgahagoda (Nilwala Ganga) | 1.24 | 🟢 Normal | 0.000 |  |
| 2026-11-29 05:03:06 | Norwood (Kelani Ganga) | 0.95 | 🟢 Normal | -0.010 |  |
| 2026-11-29 05:01:28 | Nawalapitiya (Mahaweli Ganga) | 1.27 | 🟢 Normal | -0.010 |  |
| 2026-11-29 04:48:23 | Urawa (Nilwala Ganga) | 1.16 | 🟢 Normal | -0.011 |  |
| 2026-11-29 04:14:36 | Rathnapura (Kalu Ganga) | 4.49 | 🟢 Normal | -0.017 |  |
| 2026-11-29 05:03:17 | Giriulla (Maha Oya) | 1.95 | 🟢 Normal | -0.020 |  |
| 2026-11-29 03:02:15 | Kuda Oya (Kirindi Oya) | 2.09 | 🟢 Normal | -0.020 |  |
| 2026-11-29 05:03:17 | Glencourse (Kelani Ganga) | 11.21 | 🟢 Normal | -0.020 |  |
| 2026-11-29 05:02:01 | Thanamalwila (Kirindi Oya) | 1.82 | 🟢 Normal | -0.024 |  |
| 2026-11-29 05:02:45 | Manampitiya (Mahaweli Ganga) | 1.60 | 🟢 Normal | -0.029 |  |
| 2026-11-28 18:03:25 | Galgamuwa (Mee Oya) | 0.32 | 🟢 Normal | -0.029 |  |
| 2026-11-29 05:03:01 | Badalgama (Maha Oya) | 3.22 | 🟢 Normal | -0.030 |  |
| 2026-11-28 18:03:29 | Weraganthota (Mahaweli Ganga) | -1.52 | 🟢 Normal | -0.030 |  |
| 2026-11-29 05:02:49 | Nagalagam Street (Kelani Ganga) | 0.85 | 🟢 Normal | -0.034 |  |
| 2026-11-29 04:18:47 | Deraniyagala (Kelani Ganga) | 1.14 | 🟢 Normal | -0.058 |  |
| 2026-11-29 04:21:44 | Putupaula (Kalu Ganga) | 1.30 | 🟢 Normal | -0.075 |  |
| 2026-11-29 04:02:08 | Pitabeddara (Nilwala Ganga) | 2.02 | 🟢 Normal | -0.080 |  |
| 2026-11-29 04:17:30 | Holombuwa (Kelani Ganga) | 1.00 | 🟢 Normal | -0.109 |  |
| 2026-11-29 05:02:52 | Thawalama (Gin Ganga) | 2.60 | 🟢 Normal | -0.131 |  |
| 2026-11-29 05:02:23 | Moragaswewa (Deduru Oya) | 1.38 | 🟢 Normal | -0.137 |  |
| 2026-11-29 04:53:00 | Magura (Kalu Ganga) | 3.68 | 🟢 Normal | -0.415 |  |

## River Water Level Charts by Station

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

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

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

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

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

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

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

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