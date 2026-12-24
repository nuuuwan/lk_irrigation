# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--24_22:27:13-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **351,631 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **34** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-24 22:27:13 | Thaldena (Mahaweli Ganga) | 0.73 | 🟢 Normal | 0.000 |  |
| 2026-12-24 22:16:45 | Badalgama (Maha Oya) | 2.36 | 🟢 Normal | 0.000 |  |
| 2026-12-24 22:14:47 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.41 | 🟢 Normal | -0.042 |  |
| 2026-12-24 22:14:16 | Panadugama (Nilwala Ganga) | 3.63 | 🟢 Normal | 0.034 | 🔺 Rising |
| 2026-12-24 22:11:14 | Pitabeddara (Nilwala Ganga) | 1.16 | 🟢 Normal | -0.009 |  |
| 2026-12-24 22:10:02 | Urawa (Nilwala Ganga) | 1.03 | 🟢 Normal | 0.055 | 🔺 Rising |
| 2026-12-24 22:07:39 | Baddegama (Gin Ganga) | 1.92 | 🟢 Normal | 0.049 | 🔺 Rising |
| 2026-12-24 22:06:58 | Putupaula (Kalu Ganga) | 0.20 | 🟢 Normal | -0.073 |  |
| 2026-12-24 22:06:14 | Hanwella (Kelani Ganga) | 0.80 | 🟢 Normal | -0.021 |  |
| 2026-12-24 22:06:01 | Thawalama (Gin Ganga) | 1.76 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-24 22:05:12 | Rathnapura (Kalu Ganga) | 1.17 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-24 22:04:27 | Glencourse (Kelani Ganga) | 9.15 | 🟢 Normal | 0.082 | 🔺 Rising |
| 2026-12-24 22:04:24 | Magura (Kalu Ganga) | 2.02 | 🟢 Normal | 0.058 | 🔺 Rising |
| 2026-12-24 22:03:43 | Giriulla (Maha Oya) | 1.25 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-24 22:03:39 | Dunamale (Aththanagalu Oya) | 0.91 | 🟢 Normal | -0.010 |  |
| 2026-12-24 22:03:38 | Holombuwa (Kelani Ganga) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-12-24 22:03:32 | Katharagama (Menik Ganga) | 0.25 | 🟢 Normal | -0.010 |  |
| 2026-12-24 22:03:23 | Wellawaya (Kirindi Oya) | 1.31 | 🟢 Normal | 0.000 |  |
| 2026-12-24 22:03:08 | Peradeniya (Mahaweli Ganga) | 2.12 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-24 22:03:08 | Nakkala (Kumbukkan Oya) | 1.26 | 🟢 Normal | -0.030 |  |
| 2026-12-24 22:02:58 | Norwood (Kelani Ganga) | 0.69 | 🟢 Normal | 0.000 |  |
| 2026-12-24 22:02:56 | Padiyathalawa (Maduru Oya) | 1.40 | 🟢 Normal | 0.000 |  |
| 2026-12-24 22:02:47 | Siyambalanduwa (Heda Oya) | 0.79 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-24 22:02:39 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-24 22:02:35 | Kithulgala (Kelani Ganga) | 1.59 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-24 22:02:34 | Moragaswewa (Deduru Oya) | 0.62 | 🟢 Normal | 0.123 | 🔺 Rising |
| 2026-12-24 22:02:32 | Deraniyagala (Kelani Ganga) | 0.53 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-24 22:02:20 | Ellagawa (Kalu Ganga) | 4.60 | 🟢 Normal | -0.021 |  |
| 2026-12-24 22:02:02 | Nawalapitiya (Mahaweli Ganga) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-24 22:02:02 | Nagalagam Street (Kelani Ganga) | 0.18 | 🟢 Normal | 0.000 |  |
| 2026-12-24 22:01:31 | Thanamalwila (Kirindi Oya) | 1.29 | 🟢 Normal | 0.000 |  |
| 2026-12-24 22:01:27 | Manampitiya (Mahaweli Ganga) | 2.92 | 🟢 Normal | 0.076 | 🔺 Rising |
| 2026-12-24 22:01:19 | Kuda Oya (Kirindi Oya) | 1.40 | 🟢 Normal | 0.000 |  |
| 2026-12-24 22:00:24 | Horowpothana (Yan Oya) | 2.22 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-24 22:02:34 | Moragaswewa (Deduru Oya) | 0.62 | 🟢 Normal | 0.123 | 🔺 Rising |
| 2026-12-24 22:04:27 | Glencourse (Kelani Ganga) | 9.15 | 🟢 Normal | 0.082 | 🔺 Rising |
| 2026-12-24 22:01:27 | Manampitiya (Mahaweli Ganga) | 2.92 | 🟢 Normal | 0.076 | 🔺 Rising |
| 2026-12-24 22:04:24 | Magura (Kalu Ganga) | 2.02 | 🟢 Normal | 0.058 | 🔺 Rising |
| 2026-12-24 22:10:02 | Urawa (Nilwala Ganga) | 1.03 | 🟢 Normal | 0.055 | 🔺 Rising |
| 2026-12-24 22:07:39 | Baddegama (Gin Ganga) | 1.92 | 🟢 Normal | 0.049 | 🔺 Rising |
| 2026-12-24 22:02:32 | Deraniyagala (Kelani Ganga) | 0.53 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-24 22:14:16 | Panadugama (Nilwala Ganga) | 3.63 | 🟢 Normal | 0.034 | 🔺 Rising |
| 2026-12-24 22:05:12 | Rathnapura (Kalu Ganga) | 1.17 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-24 22:03:43 | Giriulla (Maha Oya) | 1.25 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-24 18:02:09 | Thanthirimale (Malwathu Oya) | 1.15 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-24 22:03:08 | Peradeniya (Mahaweli Ganga) | 2.12 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-24 22:06:01 | Thawalama (Gin Ganga) | 1.76 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-24 18:00:14 | Weraganthota (Mahaweli Ganga) | -1.27 | 🟢 Normal | 0.012 | 🔺 Rising |
| 2026-12-24 22:02:35 | Kithulgala (Kelani Ganga) | 1.59 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-24 22:02:47 | Siyambalanduwa (Heda Oya) | 0.79 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-24 18:10:34 | Galgamuwa (Mee Oya) | 0.40 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-24 22:03:23 | Wellawaya (Kirindi Oya) | 1.31 | 🟢 Normal | 0.000 |  |
| 2026-12-24 22:02:02 | Nawalapitiya (Mahaweli Ganga) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-24 21:05:18 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-24 22:00:24 | Horowpothana (Yan Oya) | 2.22 | 🟢 Normal | 0.000 |  |
| 2026-12-24 22:02:58 | Norwood (Kelani Ganga) | 0.69 | 🟢 Normal | 0.000 |  |
| 2026-12-24 22:02:56 | Padiyathalawa (Maduru Oya) | 1.40 | 🟢 Normal | 0.000 |  |
| 2026-12-24 22:02:02 | Nagalagam Street (Kelani Ganga) | 0.18 | 🟢 Normal | 0.000 |  |
| 2026-12-24 22:02:39 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-24 22:27:13 | Thaldena (Mahaweli Ganga) | 0.73 | 🟢 Normal | 0.000 |  |
| 2026-12-24 22:16:45 | Badalgama (Maha Oya) | 2.36 | 🟢 Normal | 0.000 |  |
| 2026-12-24 22:03:38 | Holombuwa (Kelani Ganga) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-12-24 21:04:09 | Thalgahagoda (Nilwala Ganga) | 0.75 | 🟢 Normal | 0.000 |  |
| 2026-12-24 22:01:19 | Kuda Oya (Kirindi Oya) | 1.40 | 🟢 Normal | 0.000 |  |
| 2026-12-24 22:01:31 | Thanamalwila (Kirindi Oya) | 1.29 | 🟢 Normal | 0.000 |  |
| 2026-12-24 22:11:14 | Pitabeddara (Nilwala Ganga) | 1.16 | 🟢 Normal | -0.009 |  |
| 2026-12-24 22:03:39 | Dunamale (Aththanagalu Oya) | 0.91 | 🟢 Normal | -0.010 |  |
| 2026-12-24 22:03:32 | Katharagama (Menik Ganga) | 0.25 | 🟢 Normal | -0.010 |  |
| 2026-12-24 22:06:14 | Hanwella (Kelani Ganga) | 0.80 | 🟢 Normal | -0.021 |  |
| 2026-12-24 22:02:20 | Ellagawa (Kalu Ganga) | 4.60 | 🟢 Normal | -0.021 |  |
| 2026-12-24 22:03:08 | Nakkala (Kumbukkan Oya) | 1.26 | 🟢 Normal | -0.030 |  |
| 2026-12-24 22:14:47 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.41 | 🟢 Normal | -0.042 |  |
| 2026-12-24 22:06:58 | Putupaula (Kalu Ganga) | 0.20 | 🟢 Normal | -0.073 |  |

## River Water Level Charts by Station

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)