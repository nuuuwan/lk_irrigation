# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--29_22:22:13-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **356,102 measurements** from **39** stations.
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
| 2026-12-29 22:22:13 | Panadugama (Nilwala Ganga) | 3.60 | 🟢 Normal | 0.015 | 🔺 Rising |
| 2026-12-29 22:10:02 | Horowpothana (Yan Oya) | 2.52 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-29 22:10:00 | Dunamale (Aththanagalu Oya) | 1.35 | 🟢 Normal | 0.141 | 🔺 Rising |
| 2026-12-29 22:09:25 | Rathnapura (Kalu Ganga) | 1.40 | 🟢 Normal | -0.019 |  |
| 2026-12-29 22:07:43 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.34 | 🟢 Normal | -0.019 |  |
| 2026-12-29 22:07:40 | Thalgahagoda (Nilwala Ganga) | 0.53 | 🟢 Normal | 0.005 |  |
| 2026-12-29 22:07:39 | Peradeniya (Mahaweli Ganga) | 2.47 | 🟢 Normal | 0.071 | 🔺 Rising |
| 2026-12-29 22:07:31 | Glencourse (Kelani Ganga) | 9.90 | 🟢 Normal | 0.349 | 🔺 Rising |
| 2026-12-29 22:07:29 | Thanamalwila (Kirindi Oya) | 1.24 | 🟢 Normal | 0.000 |  |
| 2026-12-29 22:07:05 | Nagalagam Street (Kelani Ganga) | 0.34 | 🟢 Normal | -0.092 |  |
| 2026-12-29 22:06:58 | Thawalama (Gin Ganga) | 1.65 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-29 22:06:47 | Pitabeddara (Nilwala Ganga) | 0.84 | 🟢 Normal | 0.000 |  |
| 2026-12-29 22:05:52 | Moragaswewa (Deduru Oya) | 0.47 | 🟢 Normal | 0.000 |  |
| 2026-12-29 22:05:46 | Badalgama (Maha Oya) | 2.21 | 🟢 Normal | 0.000 |  |
| 2026-12-29 22:05:33 | Siyambalanduwa (Heda Oya) | 2.95 | 🟢 Normal | 1.711 | 🔺 Rising |
| 2026-12-29 22:05:06 | Padiyathalawa (Maduru Oya) | 1.06 | 🟢 Normal | -0.019 |  |
| 2026-12-29 22:05:02 | Manampitiya (Mahaweli Ganga) | 2.02 | 🟢 Normal | 0.000 |  |
| 2026-12-29 22:04:58 | Holombuwa (Kelani Ganga) | 0.48 | 🟢 Normal | 0.000 |  |
| 2026-12-29 22:04:31 | Urawa (Nilwala Ganga) | 0.63 | 🟢 Normal | 0.000 |  |
| 2026-12-29 22:04:00 | Nawalapitiya (Mahaweli Ganga) | 1.29 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-29 22:03:58 | Giriulla (Maha Oya) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-29 22:03:23 | Putupaula (Kalu Ganga) | 0.66 | 🟢 Normal | -0.084 |  |
| 2026-12-29 22:03:04 | Moragaswewa (Deduru Oya) | 0.47 | 🟢 Normal | 0.000 |  |
| 2026-12-29 22:02:58 | Norwood (Kelani Ganga) | 0.69 | 🟢 Normal | 0.000 |  |
| 2026-12-29 22:02:51 | Deraniyagala (Kelani Ganga) | 0.91 | 🟢 Normal | -0.192 |  |
| 2026-12-29 22:02:50 | Hanwella (Kelani Ganga) | 1.00 | 🟢 Normal | 0.080 | 🔺 Rising |
| 2026-12-29 22:02:48 | Moraketiya (Walawe Ganga) | 1.04 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-29 22:02:45 | Thaldena (Mahaweli Ganga) | 1.92 | 🟢 Normal | 0.274 | 🔺 Rising |
| 2026-12-29 22:02:35 | Yaka Wewa (Ma Oya) | 0.65 | 🟢 Normal | 0.000 |  |
| 2026-12-29 22:02:32 | Katharagama (Menik Ganga) | 0.20 | 🟢 Normal | 0.000 |  |
| 2026-12-29 22:02:25 | Kithulgala (Kelani Ganga) | 1.70 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-29 22:02:13 | Nakkala (Kumbukkan Oya) | 2.98 | 🟢 Normal | 0.127 | 🔺 Rising |
| 2026-12-29 22:02:10 | Kuda Oya (Kirindi Oya) | 1.35 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-29 22:01:56 | Ellagawa (Kalu Ganga) | 5.04 | 🟢 Normal | -0.010 |  |
| 2026-12-29 22:01:50 | Magura (Kalu Ganga) | 2.17 | 🟢 Normal | -0.030 |  |
| 2026-12-29 22:01:40 | Baddegama (Gin Ganga) | 1.50 | 🟢 Normal | 0.050 | 🔺 Rising |
| 2026-12-29 22:00:22 | Wellawaya (Kirindi Oya) | 1.96 | 🟢 Normal | 0.339 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-29 22:05:33 | Siyambalanduwa (Heda Oya) | 2.95 | 🟢 Normal | 1.711 | 🔺 Rising |
| 2026-12-29 22:07:31 | Glencourse (Kelani Ganga) | 9.90 | 🟢 Normal | 0.349 | 🔺 Rising |
| 2026-12-29 22:00:22 | Wellawaya (Kirindi Oya) | 1.96 | 🟢 Normal | 0.339 | 🔺 Rising |
| 2026-12-29 22:02:45 | Thaldena (Mahaweli Ganga) | 1.92 | 🟢 Normal | 0.274 | 🔺 Rising |
| 2026-12-29 22:10:00 | Dunamale (Aththanagalu Oya) | 1.35 | 🟢 Normal | 0.141 | 🔺 Rising |
| 2026-12-29 22:02:13 | Nakkala (Kumbukkan Oya) | 2.98 | 🟢 Normal | 0.127 | 🔺 Rising |
| 2026-12-29 22:02:50 | Hanwella (Kelani Ganga) | 1.00 | 🟢 Normal | 0.080 | 🔺 Rising |
| 2026-12-29 22:07:39 | Peradeniya (Mahaweli Ganga) | 2.47 | 🟢 Normal | 0.071 | 🔺 Rising |
| 2026-12-29 22:01:40 | Baddegama (Gin Ganga) | 1.50 | 🟢 Normal | 0.050 | 🔺 Rising |
| 2026-12-29 22:04:00 | Nawalapitiya (Mahaweli Ganga) | 1.29 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-29 22:06:58 | Thawalama (Gin Ganga) | 1.65 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-29 22:22:13 | Panadugama (Nilwala Ganga) | 3.60 | 🟢 Normal | 0.015 | 🔺 Rising |
| 2026-12-29 18:01:37 | Galgamuwa (Mee Oya) | 0.84 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-29 22:02:48 | Moraketiya (Walawe Ganga) | 1.04 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-29 22:02:10 | Kuda Oya (Kirindi Oya) | 1.35 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-29 22:02:25 | Kithulgala (Kelani Ganga) | 1.70 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-29 22:10:02 | Horowpothana (Yan Oya) | 2.52 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-29 22:07:40 | Thalgahagoda (Nilwala Ganga) | 0.53 | 🟢 Normal | 0.005 |  |
| 2026-12-29 22:05:52 | Moragaswewa (Deduru Oya) | 0.47 | 🟢 Normal | 0.000 |  |
| 2026-12-29 22:02:35 | Yaka Wewa (Ma Oya) | 0.65 | 🟢 Normal | 0.000 |  |
| 2026-12-29 22:03:58 | Giriulla (Maha Oya) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-29 22:06:47 | Pitabeddara (Nilwala Ganga) | 0.84 | 🟢 Normal | 0.000 |  |
| 2026-12-29 22:02:58 | Norwood (Kelani Ganga) | 0.69 | 🟢 Normal | 0.000 |  |
| 2026-12-29 22:02:32 | Katharagama (Menik Ganga) | 0.20 | 🟢 Normal | 0.000 |  |
| 2026-12-29 22:05:46 | Badalgama (Maha Oya) | 2.21 | 🟢 Normal | 0.000 |  |
| 2026-12-29 22:04:58 | Holombuwa (Kelani Ganga) | 0.48 | 🟢 Normal | 0.000 |  |
| 2026-12-29 22:05:02 | Manampitiya (Mahaweli Ganga) | 2.02 | 🟢 Normal | 0.000 |  |
| 2026-12-29 18:07:48 | Thanthirimale (Malwathu Oya) | 1.49 | 🟢 Normal | 0.000 |  |
| 2026-12-29 22:04:31 | Urawa (Nilwala Ganga) | 0.63 | 🟢 Normal | 0.000 |  |
| 2026-12-29 22:07:29 | Thanamalwila (Kirindi Oya) | 1.24 | 🟢 Normal | 0.000 |  |
| 2026-12-29 22:01:56 | Ellagawa (Kalu Ganga) | 5.04 | 🟢 Normal | -0.010 |  |
| 2026-12-29 22:07:43 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.34 | 🟢 Normal | -0.019 |  |
| 2026-12-29 22:05:06 | Padiyathalawa (Maduru Oya) | 1.06 | 🟢 Normal | -0.019 |  |
| 2026-12-29 22:09:25 | Rathnapura (Kalu Ganga) | 1.40 | 🟢 Normal | -0.019 |  |
| 2026-12-29 22:01:50 | Magura (Kalu Ganga) | 2.17 | 🟢 Normal | -0.030 |  |
| 2026-12-29 18:00:13 | Weraganthota (Mahaweli Ganga) | -1.30 | 🟢 Normal | -0.040 |  |
| 2026-12-29 22:03:23 | Putupaula (Kalu Ganga) | 0.66 | 🟢 Normal | -0.084 |  |
| 2026-12-29 22:07:05 | Nagalagam Street (Kelani Ganga) | 0.34 | 🟢 Normal | -0.092 |  |
| 2026-12-29 22:02:51 | Deraniyagala (Kelani Ganga) | 0.91 | 🟢 Normal | -0.192 |  |

## River Water Level Charts by Station

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)