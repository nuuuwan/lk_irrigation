# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--20_09:26:57-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **347,544 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **37** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-20 09:26:57 | Thalgahagoda (Nilwala Ganga) | 0.83 | 🟢 Normal | -0.024 |  |
| 2026-12-20 09:10:46 | Galgamuwa (Mee Oya) | 0.40 | 🟢 Normal | 0.000 |  |
| 2026-12-20 09:09:45 | Glencourse (Kelani Ganga) | 9.57 | 🟢 Normal | -0.019 |  |
| 2026-12-20 09:07:29 | Urawa (Nilwala Ganga) | 1.10 | 🟢 Normal | -0.019 |  |
| 2026-12-20 09:06:26 | Nagalagam Street (Kelani Ganga) | 0.35 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-20 09:05:47 | Baddegama (Gin Ganga) | 1.25 | 🟢 Normal | 0.000 |  |
| 2026-12-20 09:05:44 | Norwood (Kelani Ganga) | 0.74 | 🟢 Normal | 0.000 |  |
| 2026-12-20 09:05:29 | Kithulgala (Kelani Ganga) | 1.22 | 🟢 Normal | -0.097 |  |
| 2026-12-20 09:05:13 | Magura (Kalu Ganga) | 1.25 | 🟢 Normal | -0.009 |  |
| 2026-12-20 09:05:02 | Holombuwa (Kelani Ganga) | 0.59 | 🟢 Normal | 0.000 |  |
| 2026-12-20 09:04:43 | Giriulla (Maha Oya) | 1.38 | 🟢 Normal | 0.000 |  |
| 2026-12-20 09:04:40 | Katharagama (Menik Ganga) | 0.54 | 🟢 Normal | 0.000 |  |
| 2026-12-20 09:04:29 | Panadugama (Nilwala Ganga) | 3.78 | 🟢 Normal | -0.019 |  |
| 2026-12-20 09:04:16 | Deraniyagala (Kelani Ganga) | 0.58 | 🟢 Normal | 0.058 | 🔺 Rising |
| 2026-12-20 09:03:53 | Wellawaya (Kirindi Oya) | 1.02 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-20 09:03:38 | Moragaswewa (Deduru Oya) | 1.11 | 🟢 Normal | 0.000 |  |
| 2026-12-20 09:03:37 | Kalawellawa (Millakanda) (Kalu Ganga) | 1.97 | 🟢 Normal | -0.033 |  |
| 2026-12-20 09:03:31 | Rathnapura (Kalu Ganga) | 1.24 | 🟢 Normal | 0.000 |  |
| 2026-12-20 09:03:16 | Dunamale (Aththanagalu Oya) | 1.16 | 🟢 Normal | 0.000 |  |
| 2026-12-20 09:03:14 | Kuda Oya (Kirindi Oya) | 1.50 | 🟢 Normal | 0.000 |  |
| 2026-12-20 09:03:09 | Weraganthota (Mahaweli Ganga) | -1.06 | 🟢 Normal | -0.040 |  |
| 2026-12-20 09:02:55 | Hanwella (Kelani Ganga) | 1.35 | 🟢 Normal | -0.020 |  |
| 2026-12-20 09:02:43 | Pitabeddara (Nilwala Ganga) | 1.27 | 🟢 Normal | 0.000 |  |
| 2026-12-20 09:02:43 | Peradeniya (Mahaweli Ganga) | 2.28 | 🟢 Normal | 0.053 | 🔺 Rising |
| 2026-12-20 09:02:41 | Moraketiya (Walawe Ganga) | 1.80 | 🟢 Normal | 0.000 |  |
| 2026-12-20 09:02:24 | Badalgama (Maha Oya) | 2.60 | 🟢 Normal | 0.000 |  |
| 2026-12-20 09:02:19 | Padiyathalawa (Maduru Oya) | 1.13 | 🟢 Normal | 0.049 | 🔺 Rising |
| 2026-12-20 09:02:15 | Putupaula (Kalu Ganga) | 0.42 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-20 09:02:10 | Thawalama (Gin Ganga) | 1.57 | 🟢 Normal | -0.030 |  |
| 2026-12-20 09:01:51 | Thanamalwila (Kirindi Oya) | 1.04 | 🟢 Normal | 0.000 |  |
| 2026-12-20 09:01:34 | Nawalapitiya (Mahaweli Ganga) | 1.07 | 🟢 Normal | 0.000 |  |
| 2026-12-20 09:01:33 | Manampitiya (Mahaweli Ganga) | 2.51 | 🟢 Normal | 0.000 |  |
| 2026-12-20 09:01:24 | Ellagawa (Kalu Ganga) | 4.72 | 🟢 Normal | -0.010 |  |
| 2026-12-20 09:01:20 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-20 09:01:16 | Horowpothana (Yan Oya) | 2.15 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-20 09:01:11 | Thanthirimale (Malwathu Oya) | 1.94 | 🟢 Normal | 0.000 |  |
| 2026-12-20 09:01:02 | Siyambalanduwa (Heda Oya) | 0.98 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-20 09:04:16 | Deraniyagala (Kelani Ganga) | 0.58 | 🟢 Normal | 0.058 | 🔺 Rising |
| 2026-12-20 09:02:43 | Peradeniya (Mahaweli Ganga) | 2.28 | 🟢 Normal | 0.053 | 🔺 Rising |
| 2026-12-20 09:02:19 | Padiyathalawa (Maduru Oya) | 1.13 | 🟢 Normal | 0.049 | 🔺 Rising |
| 2026-12-20 09:03:53 | Wellawaya (Kirindi Oya) | 1.02 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-20 09:06:26 | Nagalagam Street (Kelani Ganga) | 0.35 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-20 09:02:15 | Putupaula (Kalu Ganga) | 0.42 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-20 09:01:16 | Horowpothana (Yan Oya) | 2.15 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-20 08:00:07 | Nakkala (Kumbukkan Oya) | 1.24 | 🟢 Normal | 0.000 |  |
| 2026-12-20 09:03:38 | Moragaswewa (Deduru Oya) | 1.11 | 🟢 Normal | 0.000 |  |
| 2026-12-20 09:01:34 | Nawalapitiya (Mahaweli Ganga) | 1.07 | 🟢 Normal | 0.000 |  |
| 2026-12-20 09:01:20 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-20 09:04:43 | Giriulla (Maha Oya) | 1.38 | 🟢 Normal | 0.000 |  |
| 2026-12-20 09:10:46 | Galgamuwa (Mee Oya) | 0.40 | 🟢 Normal | 0.000 |  |
| 2026-12-20 09:02:43 | Pitabeddara (Nilwala Ganga) | 1.27 | 🟢 Normal | 0.000 |  |
| 2026-12-20 09:05:44 | Norwood (Kelani Ganga) | 0.74 | 🟢 Normal | 0.000 |  |
| 2026-12-20 09:05:47 | Baddegama (Gin Ganga) | 1.25 | 🟢 Normal | 0.000 |  |
| 2026-12-20 09:02:41 | Moraketiya (Walawe Ganga) | 1.80 | 🟢 Normal | 0.000 |  |
| 2026-12-20 09:01:02 | Siyambalanduwa (Heda Oya) | 0.98 | 🟢 Normal | 0.000 |  |
| 2026-12-20 09:03:16 | Dunamale (Aththanagalu Oya) | 1.16 | 🟢 Normal | 0.000 |  |
| 2026-12-20 09:04:40 | Katharagama (Menik Ganga) | 0.54 | 🟢 Normal | 0.000 |  |
| 2026-12-20 09:02:24 | Badalgama (Maha Oya) | 2.60 | 🟢 Normal | 0.000 |  |
| 2026-12-20 09:05:02 | Holombuwa (Kelani Ganga) | 0.59 | 🟢 Normal | 0.000 |  |
| 2026-12-20 09:01:33 | Manampitiya (Mahaweli Ganga) | 2.51 | 🟢 Normal | 0.000 |  |
| 2026-12-20 09:03:31 | Rathnapura (Kalu Ganga) | 1.24 | 🟢 Normal | 0.000 |  |
| 2026-12-20 09:01:11 | Thanthirimale (Malwathu Oya) | 1.94 | 🟢 Normal | 0.000 |  |
| 2026-12-20 09:03:14 | Kuda Oya (Kirindi Oya) | 1.50 | 🟢 Normal | 0.000 |  |
| 2026-12-20 09:01:51 | Thanamalwila (Kirindi Oya) | 1.04 | 🟢 Normal | 0.000 |  |
| 2026-12-20 09:05:13 | Magura (Kalu Ganga) | 1.25 | 🟢 Normal | -0.009 |  |
| 2026-12-20 09:01:24 | Ellagawa (Kalu Ganga) | 4.72 | 🟢 Normal | -0.010 |  |
| 2026-12-20 08:03:23 | Thaldena (Mahaweli Ganga) | 1.09 | 🟢 Normal | -0.011 |  |
| 2026-12-20 09:09:45 | Glencourse (Kelani Ganga) | 9.57 | 🟢 Normal | -0.019 |  |
| 2026-12-20 09:07:29 | Urawa (Nilwala Ganga) | 1.10 | 🟢 Normal | -0.019 |  |
| 2026-12-20 09:04:29 | Panadugama (Nilwala Ganga) | 3.78 | 🟢 Normal | -0.019 |  |
| 2026-12-20 09:02:55 | Hanwella (Kelani Ganga) | 1.35 | 🟢 Normal | -0.020 |  |
| 2026-12-20 09:26:57 | Thalgahagoda (Nilwala Ganga) | 0.83 | 🟢 Normal | -0.024 |  |
| 2026-12-20 09:02:10 | Thawalama (Gin Ganga) | 1.57 | 🟢 Normal | -0.030 |  |
| 2026-12-20 09:03:37 | Kalawellawa (Millakanda) (Kalu Ganga) | 1.97 | 🟢 Normal | -0.033 |  |
| 2026-12-20 09:03:09 | Weraganthota (Mahaweli Ganga) | -1.06 | 🟢 Normal | -0.040 |  |
| 2026-12-20 09:05:29 | Kithulgala (Kelani Ganga) | 1.22 | 🟢 Normal | -0.097 |  |

## River Water Level Charts by Station

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)