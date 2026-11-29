# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--11--29_17:21:25-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **329,049 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Urawa — Alert; 🟡 Panadugama — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **39** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-11-29 17:21:25 | Thalgahagoda (Nilwala Ganga) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-11-29 17:19:06 | Magura (Kalu Ganga) | 2.59 | 🟢 Normal | 0.118 | 🔺 Rising |
| 2026-11-29 17:13:33 | Yaka Wewa (Ma Oya) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-11-29 17:13:12 | Dunamale (Aththanagalu Oya) | 2.80 | 🟢 Normal | -0.068 |  |
| 2026-11-29 17:10:50 | Nakkala (Kumbukkan Oya) | 0.89 | 🟢 Normal | -0.009 |  |
| 2026-11-29 17:10:12 | Peradeniya (Mahaweli Ganga) | 2.50 | 🟢 Normal | 0.018 | 🔺 Rising |
| 2026-11-29 17:08:13 | Baddegama (Gin Ganga) | 2.53 | 🟢 Normal | -0.058 |  |
| 2026-11-29 17:06:52 | Holombuwa (Kelani Ganga) | 0.93 | 🟢 Normal | -0.020 |  |
| 2026-11-29 17:06:38 | Panadugama (Nilwala Ganga) | 5.06 | 🟡 Alert | 0.029 | 🔺 Rising |
| 2026-11-29 17:06:13 | Badalgama (Maha Oya) | 3.06 | 🟢 Normal | -0.021 |  |
| 2026-11-29 17:05:59 | Galgamuwa (Mee Oya) | 0.22 | 🟢 Normal | -0.020 |  |
| 2026-11-29 17:05:58 | Norwood (Kelani Ganga) | 0.88 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-11-29 17:05:33 | Nagalagam Street (Kelani Ganga) | 0.64 | 🟢 Normal | -0.029 |  |
| 2026-11-29 17:05:07 | Siyambalanduwa (Heda Oya) | 0.68 | 🟢 Normal | 0.000 |  |
| 2026-11-29 17:05:02 | Glencourse (Kelani Ganga) | 10.20 | 🟢 Normal | -0.062 |  |
| 2026-11-29 17:04:53 | Giriulla (Maha Oya) | 1.76 | 🟢 Normal | -0.019 |  |
| 2026-11-29 17:04:44 | Rathnapura (Kalu Ganga) | 2.60 | 🟢 Normal | -0.087 |  |
| 2026-11-29 17:03:58 | Urawa (Nilwala Ganga) | 2.98 | 🟡 Alert | 0.596 | 🔺 Rising |
| 2026-11-29 17:03:21 | Kithulgala (Kelani Ganga) | 1.69 | 🟢 Normal | 0.224 | 🔺 Rising |
| 2026-11-29 17:03:17 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.66 | 🟢 Normal | -0.049 |  |
| 2026-11-29 17:02:54 | Thaldena (Mahaweli Ganga) | 0.54 | 🟢 Normal | 0.000 |  |
| 2026-11-29 17:02:46 | Moraketiya (Walawe Ganga) | 1.65 | 🟢 Normal | -0.108 |  |
| 2026-11-29 17:02:46 | Katharagama (Menik Ganga) | 0.36 | 🟢 Normal | 0.000 |  |
| 2026-11-29 17:02:43 | Hanwella (Kelani Ganga) | 2.45 | 🟢 Normal | -0.071 |  |
| 2026-11-29 17:02:27 | Thanthirimale (Malwathu Oya) | 1.33 | 🟢 Normal | 0.000 |  |
| 2026-11-29 17:02:19 | Deraniyagala (Kelani Ganga) | 0.90 | 🟢 Normal | -0.089 |  |
| 2026-11-29 17:02:16 | Padiyathalawa (Maduru Oya) | 0.51 | 🟢 Normal | 0.000 |  |
| 2026-11-29 17:02:14 | Nawalapitiya (Mahaweli Ganga) | 1.23 | 🟢 Normal | 0.000 |  |
| 2026-11-29 17:02:04 | Moragaswewa (Deduru Oya) | 1.18 | 🟢 Normal | 0.000 |  |
| 2026-11-29 17:02:01 | Ellagawa (Kalu Ganga) | 6.74 | 🟢 Normal | -0.072 |  |
| 2026-11-29 17:02:01 | Thawalama (Gin Ganga) | 1.96 | 🟢 Normal | 0.053 | 🔺 Rising |
| 2026-11-29 17:01:51 | Horowpothana (Yan Oya) | 2.15 | 🟢 Normal | -0.010 |  |
| 2026-11-29 17:01:49 | Putupaula (Kalu Ganga) | 1.52 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-11-29 17:01:46 | Thanamalwila (Kirindi Oya) | 1.60 | 🟢 Normal | -0.020 |  |
| 2026-11-29 17:01:26 | Manampitiya (Mahaweli Ganga) | 1.68 | 🟢 Normal | -0.021 |  |
| 2026-11-29 17:01:11 | Kuda Oya (Kirindi Oya) | 1.94 | 🟢 Normal | 0.000 |  |
| 2026-11-29 17:00:50 | Pitabeddara (Nilwala Ganga) | 3.05 | 🟢 Normal | 0.817 | 🔺 Rising |
| 2026-11-29 17:00:46 | Weraganthota (Mahaweli Ganga) | -2.77 | 🟢 Normal | -0.130 |  |
| 2026-11-29 17:00:39 | Wellawaya (Kirindi Oya) | 1.26 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-11-29 17:03:58 | Urawa (Nilwala Ganga) | 2.98 | 🟡 Alert | 0.596 | 🔺 Rising |
| 2026-11-29 17:06:38 | Panadugama (Nilwala Ganga) | 5.06 | 🟡 Alert | 0.029 | 🔺 Rising |
| 2026-11-29 17:00:50 | Pitabeddara (Nilwala Ganga) | 3.05 | 🟢 Normal | 0.817 | 🔺 Rising |
| 2026-11-29 17:03:21 | Kithulgala (Kelani Ganga) | 1.69 | 🟢 Normal | 0.224 | 🔺 Rising |
| 2026-11-29 17:19:06 | Magura (Kalu Ganga) | 2.59 | 🟢 Normal | 0.118 | 🔺 Rising |
| 2026-11-29 17:02:01 | Thawalama (Gin Ganga) | 1.96 | 🟢 Normal | 0.053 | 🔺 Rising |
| 2026-11-29 17:01:49 | Putupaula (Kalu Ganga) | 1.52 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-11-29 17:10:12 | Peradeniya (Mahaweli Ganga) | 2.50 | 🟢 Normal | 0.018 | 🔺 Rising |
| 2026-11-29 17:05:58 | Norwood (Kelani Ganga) | 0.88 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-11-29 17:00:39 | Wellawaya (Kirindi Oya) | 1.26 | 🟢 Normal | 0.000 |  |
| 2026-11-29 17:02:04 | Moragaswewa (Deduru Oya) | 1.18 | 🟢 Normal | 0.000 |  |
| 2026-11-29 17:02:14 | Nawalapitiya (Mahaweli Ganga) | 1.23 | 🟢 Normal | 0.000 |  |
| 2026-11-29 17:13:33 | Yaka Wewa (Ma Oya) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-11-29 17:02:16 | Padiyathalawa (Maduru Oya) | 0.51 | 🟢 Normal | 0.000 |  |
| 2026-11-29 17:05:07 | Siyambalanduwa (Heda Oya) | 0.68 | 🟢 Normal | 0.000 |  |
| 2026-11-29 17:02:54 | Thaldena (Mahaweli Ganga) | 0.54 | 🟢 Normal | 0.000 |  |
| 2026-11-29 17:02:46 | Katharagama (Menik Ganga) | 0.36 | 🟢 Normal | 0.000 |  |
| 2026-11-29 17:02:27 | Thanthirimale (Malwathu Oya) | 1.33 | 🟢 Normal | 0.000 |  |
| 2026-11-29 17:21:25 | Thalgahagoda (Nilwala Ganga) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-11-29 17:01:11 | Kuda Oya (Kirindi Oya) | 1.94 | 🟢 Normal | 0.000 |  |
| 2026-11-29 17:10:50 | Nakkala (Kumbukkan Oya) | 0.89 | 🟢 Normal | -0.009 |  |
| 2026-11-29 17:01:51 | Horowpothana (Yan Oya) | 2.15 | 🟢 Normal | -0.010 |  |
| 2026-11-29 17:04:53 | Giriulla (Maha Oya) | 1.76 | 🟢 Normal | -0.019 |  |
| 2026-11-29 17:05:59 | Galgamuwa (Mee Oya) | 0.22 | 🟢 Normal | -0.020 |  |
| 2026-11-29 17:01:46 | Thanamalwila (Kirindi Oya) | 1.60 | 🟢 Normal | -0.020 |  |
| 2026-11-29 17:06:52 | Holombuwa (Kelani Ganga) | 0.93 | 🟢 Normal | -0.020 |  |
| 2026-11-29 17:01:26 | Manampitiya (Mahaweli Ganga) | 1.68 | 🟢 Normal | -0.021 |  |
| 2026-11-29 17:06:13 | Badalgama (Maha Oya) | 3.06 | 🟢 Normal | -0.021 |  |
| 2026-11-29 17:05:33 | Nagalagam Street (Kelani Ganga) | 0.64 | 🟢 Normal | -0.029 |  |
| 2026-11-29 17:03:17 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.66 | 🟢 Normal | -0.049 |  |
| 2026-11-29 17:08:13 | Baddegama (Gin Ganga) | 2.53 | 🟢 Normal | -0.058 |  |
| 2026-11-29 17:05:02 | Glencourse (Kelani Ganga) | 10.20 | 🟢 Normal | -0.062 |  |
| 2026-11-29 17:13:12 | Dunamale (Aththanagalu Oya) | 2.80 | 🟢 Normal | -0.068 |  |
| 2026-11-29 17:02:43 | Hanwella (Kelani Ganga) | 2.45 | 🟢 Normal | -0.071 |  |
| 2026-11-29 17:02:01 | Ellagawa (Kalu Ganga) | 6.74 | 🟢 Normal | -0.072 |  |
| 2026-11-29 17:04:44 | Rathnapura (Kalu Ganga) | 2.60 | 🟢 Normal | -0.087 |  |
| 2026-11-29 17:02:19 | Deraniyagala (Kelani Ganga) | 0.90 | 🟢 Normal | -0.089 |  |
| 2026-11-29 17:02:46 | Moraketiya (Walawe Ganga) | 1.65 | 🟢 Normal | -0.108 |  |
| 2026-11-29 17:00:46 | Weraganthota (Mahaweli Ganga) | -2.77 | 🟢 Normal | -0.130 |  |

## River Water Level Charts by Station

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)