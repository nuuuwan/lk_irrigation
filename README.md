# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--11_20:12:47-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **339,883 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟠 Thanthirimale — Minor Flood; 🟡 Manampitiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **37** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-11 20:12:47 | Kithulgala (Kelani Ganga) | 1.83 | 🟢 Normal | -0.101 |  |
| 2026-12-11 20:07:53 | Horowpothana (Yan Oya) | 2.45 | 🟢 Normal | -0.019 |  |
| 2026-12-11 20:07:35 | Urawa (Nilwala Ganga) | 0.81 | 🟢 Normal | 0.000 |  |
| 2026-12-11 20:06:40 | Panadugama (Nilwala Ganga) | 3.56 | 🟢 Normal | 0.000 |  |
| 2026-12-11 20:05:21 | Hanwella (Kelani Ganga) | 1.61 | 🟢 Normal | -0.030 |  |
| 2026-12-11 20:05:14 | Giriulla (Maha Oya) | 1.95 | 🟢 Normal | -0.010 |  |
| 2026-12-11 20:05:09 | Glencourse (Kelani Ganga) | 9.73 | 🟢 Normal | -0.029 |  |
| 2026-12-11 20:04:50 | Magura (Kalu Ganga) | 1.45 | 🟢 Normal | 0.000 |  |
| 2026-12-11 20:04:34 | Katharagama (Menik Ganga) | 1.19 | 🟢 Normal | -0.010 |  |
| 2026-12-11 20:04:26 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.25 | 🟢 Normal | -0.034 |  |
| 2026-12-11 20:04:24 | Badalgama (Maha Oya) | 3.14 | 🟢 Normal | -0.010 |  |
| 2026-12-11 20:04:05 | Padiyathalawa (Maduru Oya) | 1.22 | 🟢 Normal | -0.020 |  |
| 2026-12-11 20:04:02 | Baddegama (Gin Ganga) | 1.23 | 🟢 Normal | -0.010 |  |
| 2026-12-11 20:03:51 | Thawalama (Gin Ganga) | 1.83 | 🟢 Normal | 0.071 | 🔺 Rising |
| 2026-12-11 20:03:49 | Thaldena (Mahaweli Ganga) | 1.03 | 🟢 Normal | -0.010 |  |
| 2026-12-11 20:03:35 | Nawalapitiya (Mahaweli Ganga) | 1.26 | 🟢 Normal | 0.000 |  |
| 2026-12-11 20:03:27 | Moragaswewa (Deduru Oya) | 1.90 | 🟢 Normal | 0.000 |  |
| 2026-12-11 20:03:18 | Norwood (Kelani Ganga) | 0.84 | 🟢 Normal | 0.000 |  |
| 2026-12-11 20:03:16 | Peradeniya (Mahaweli Ganga) | 3.40 | 🟢 Normal | -0.059 |  |
| 2026-12-11 20:02:56 | Ellagawa (Kalu Ganga) | 4.98 | 🟢 Normal | -0.020 |  |
| 2026-12-11 20:02:49 | Pitabeddara (Nilwala Ganga) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-11 20:02:37 | Kuda Oya (Kirindi Oya) | 1.64 | 🟢 Normal | -0.010 |  |
| 2026-12-11 20:02:32 | Holombuwa (Kelani Ganga) | 0.85 | 🟢 Normal | -0.011 |  |
| 2026-12-11 20:02:19 | Dunamale (Aththanagalu Oya) | 1.48 | 🟢 Normal | 0.000 |  |
| 2026-12-11 20:02:17 | Deraniyagala (Kelani Ganga) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-11 20:02:14 | Putupaula (Kalu Ganga) | 0.65 | 🟢 Normal | -0.040 |  |
| 2026-12-11 20:02:06 | Moragaswewa (Deduru Oya) | 1.90 | 🟢 Normal | 0.000 |  |
| 2026-12-11 20:01:56 | Siyambalanduwa (Heda Oya) | 1.14 | 🟢 Normal | -0.010 |  |
| 2026-12-11 20:01:40 | Yaka Wewa (Ma Oya) | 0.59 | 🟢 Normal | 0.000 |  |
| 2026-12-11 20:01:37 | Nagalagam Street (Kelani Ganga) | 0.24 | 🟢 Normal | -0.090 |  |
| 2026-12-11 20:01:24 | Wellawaya (Kirindi Oya) | 0.99 | 🟢 Normal | -0.010 |  |
| 2026-12-11 20:01:18 | Thanamalwila (Kirindi Oya) | 1.10 | 🟢 Normal | -0.010 |  |
| 2026-12-11 20:01:09 | Rathnapura (Kalu Ganga) | 1.48 | 🟢 Normal | -0.011 |  |
| 2026-12-11 20:00:38 | Moraketiya (Walawe Ganga) | 1.09 | 🟢 Normal | 0.000 |  |
| 2026-12-11 20:00:37 | Nakkala (Kumbukkan Oya) | 1.61 | 🟢 Normal | -0.010 |  |
| 2026-12-11 20:00:23 | Thalgahagoda (Nilwala Ganga) | 0.92 | 🟢 Normal | 0.000 |  |
| 2026-12-11 20:00:22 | Manampitiya (Mahaweli Ganga) | 3.62 | 🟡 Alert | -0.031 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-11 18:00:40 | Thanthirimale (Malwathu Oya) | 7.07 | 🟠 Minor Flood | -0.021 |  |
| 2026-12-11 20:00:22 | Manampitiya (Mahaweli Ganga) | 3.62 | 🟡 Alert | -0.031 |  |
| 2026-12-11 20:03:51 | Thawalama (Gin Ganga) | 1.83 | 🟢 Normal | 0.071 | 🔺 Rising |
| 2026-12-11 20:03:27 | Moragaswewa (Deduru Oya) | 1.90 | 🟢 Normal | 0.000 |  |
| 2026-12-11 20:03:35 | Nawalapitiya (Mahaweli Ganga) | 1.26 | 🟢 Normal | 0.000 |  |
| 2026-12-11 20:01:40 | Yaka Wewa (Ma Oya) | 0.59 | 🟢 Normal | 0.000 |  |
| 2026-12-11 20:04:50 | Magura (Kalu Ganga) | 1.45 | 🟢 Normal | 0.000 |  |
| 2026-12-11 20:02:49 | Pitabeddara (Nilwala Ganga) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-11 20:03:18 | Norwood (Kelani Ganga) | 0.84 | 🟢 Normal | 0.000 |  |
| 2026-12-11 20:02:17 | Deraniyagala (Kelani Ganga) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-11 20:06:40 | Panadugama (Nilwala Ganga) | 3.56 | 🟢 Normal | 0.000 |  |
| 2026-12-11 20:00:38 | Moraketiya (Walawe Ganga) | 1.09 | 🟢 Normal | 0.000 |  |
| 2026-12-11 20:02:19 | Dunamale (Aththanagalu Oya) | 1.48 | 🟢 Normal | 0.000 |  |
| 2026-12-11 20:07:35 | Urawa (Nilwala Ganga) | 0.81 | 🟢 Normal | 0.000 |  |
| 2026-12-11 20:00:23 | Thalgahagoda (Nilwala Ganga) | 0.92 | 🟢 Normal | 0.000 |  |
| 2026-12-11 20:04:34 | Katharagama (Menik Ganga) | 1.19 | 🟢 Normal | -0.010 |  |
| 2026-12-11 20:05:14 | Giriulla (Maha Oya) | 1.95 | 🟢 Normal | -0.010 |  |
| 2026-12-11 20:02:37 | Kuda Oya (Kirindi Oya) | 1.64 | 🟢 Normal | -0.010 |  |
| 2026-12-11 20:04:24 | Badalgama (Maha Oya) | 3.14 | 🟢 Normal | -0.010 |  |
| 2026-12-11 20:00:37 | Nakkala (Kumbukkan Oya) | 1.61 | 🟢 Normal | -0.010 |  |
| 2026-12-11 20:01:18 | Thanamalwila (Kirindi Oya) | 1.10 | 🟢 Normal | -0.010 |  |
| 2026-12-11 20:01:56 | Siyambalanduwa (Heda Oya) | 1.14 | 🟢 Normal | -0.010 |  |
| 2026-12-11 20:04:02 | Baddegama (Gin Ganga) | 1.23 | 🟢 Normal | -0.010 |  |
| 2026-12-11 20:01:24 | Wellawaya (Kirindi Oya) | 0.99 | 🟢 Normal | -0.010 |  |
| 2026-12-11 20:03:49 | Thaldena (Mahaweli Ganga) | 1.03 | 🟢 Normal | -0.010 |  |
| 2026-12-11 20:01:09 | Rathnapura (Kalu Ganga) | 1.48 | 🟢 Normal | -0.011 |  |
| 2026-12-11 20:02:32 | Holombuwa (Kelani Ganga) | 0.85 | 🟢 Normal | -0.011 |  |
| 2026-12-11 20:07:53 | Horowpothana (Yan Oya) | 2.45 | 🟢 Normal | -0.019 |  |
| 2026-12-11 20:04:05 | Padiyathalawa (Maduru Oya) | 1.22 | 🟢 Normal | -0.020 |  |
| 2026-12-11 20:02:56 | Ellagawa (Kalu Ganga) | 4.98 | 🟢 Normal | -0.020 |  |
| 2026-12-11 20:05:09 | Glencourse (Kelani Ganga) | 9.73 | 🟢 Normal | -0.029 |  |
| 2026-12-11 20:05:21 | Hanwella (Kelani Ganga) | 1.61 | 🟢 Normal | -0.030 |  |
| 2026-12-11 20:04:26 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.25 | 🟢 Normal | -0.034 |  |
| 2026-12-11 20:02:14 | Putupaula (Kalu Ganga) | 0.65 | 🟢 Normal | -0.040 |  |
| 2026-12-11 18:01:42 | Weraganthota (Mahaweli Ganga) | -0.24 | 🟢 Normal | -0.049 |  |
| 2026-12-11 18:02:53 | Galgamuwa (Mee Oya) | 1.68 | 🟢 Normal | -0.054 |  |
| 2026-12-11 20:03:16 | Peradeniya (Mahaweli Ganga) | 3.40 | 🟢 Normal | -0.059 |  |
| 2026-12-11 20:01:37 | Nagalagam Street (Kelani Ganga) | 0.24 | 🟢 Normal | -0.090 |  |
| 2026-12-11 20:12:47 | Kithulgala (Kelani Ganga) | 1.83 | 🟢 Normal | -0.101 |  |

## River Water Level Charts by Station

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)