# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--16_14:14:06-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **344,149 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **39** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-16 14:14:06 | Rathnapura (Kalu Ganga) | 1.92 | 🟢 Normal | -0.034 |  |
| 2026-12-16 14:13:49 | Panadugama (Nilwala Ganga) | 4.19 | 🟢 Normal | -0.043 |  |
| 2026-12-16 14:13:41 | Dunamale (Aththanagalu Oya) | 2.34 | 🟢 Normal | -0.017 |  |
| 2026-12-16 14:12:05 | Pitabeddara (Nilwala Ganga) | 1.08 | 🟢 Normal | -0.009 |  |
| 2026-12-16 14:11:23 | Giriulla (Maha Oya) | 1.82 | 🟢 Normal | -0.009 |  |
| 2026-12-16 14:09:13 | Baddegama (Gin Ganga) | 2.14 | 🟢 Normal | -0.032 |  |
| 2026-12-16 14:08:56 | Urawa (Nilwala Ganga) | 1.11 | 🟢 Normal | -0.010 |  |
| 2026-12-16 14:08:22 | Thanthirimale (Malwathu Oya) | 2.24 | 🟢 Normal | -0.009 |  |
| 2026-12-16 14:07:49 | Thanamalwila (Kirindi Oya) | 1.22 | 🟢 Normal | -0.009 |  |
| 2026-12-16 14:07:06 | Peradeniya (Mahaweli Ganga) | 3.25 | 🟢 Normal | -0.019 |  |
| 2026-12-16 14:06:58 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-16 14:06:40 | Thaldena (Mahaweli Ganga) | 0.81 | 🟢 Normal | -0.009 |  |
| 2026-12-16 14:06:02 | Nagalagam Street (Kelani Ganga) | 0.40 | 🟢 Normal | 0.094 | 🔺 Rising |
| 2026-12-16 14:06:00 | Badalgama (Maha Oya) | 3.07 | 🟢 Normal | -0.019 |  |
| 2026-12-16 14:05:08 | Magura (Kalu Ganga) | 1.67 | 🟢 Normal | -0.019 |  |
| 2026-12-16 14:04:48 | Kuda Oya (Kirindi Oya) | 1.56 | 🟢 Normal | -0.012 |  |
| 2026-12-16 14:04:46 | Putupaula (Kalu Ganga) | 1.13 | 🟢 Normal | -0.038 |  |
| 2026-12-16 14:04:14 | Thalgahagoda (Nilwala Ganga) | 1.02 | 🟢 Normal | -0.043 |  |
| 2026-12-16 14:04:01 | Thawalama (Gin Ganga) | 1.78 | 🟢 Normal | -0.022 |  |
| 2026-12-16 14:03:50 | Holombuwa (Kelani Ganga) | 0.79 | 🟢 Normal | 0.000 |  |
| 2026-12-16 14:03:28 | Norwood (Kelani Ganga) | 0.83 | 🟢 Normal | 0.000 |  |
| 2026-12-16 14:03:22 | Ellagawa (Kalu Ganga) | 6.19 | 🟢 Normal | -0.110 |  |
| 2026-12-16 14:03:15 | Galgamuwa (Mee Oya) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-16 14:03:12 | Horowpothana (Yan Oya) | 2.28 | 🟢 Normal | -0.022 |  |
| 2026-12-16 14:03:11 | Moragaswewa (Deduru Oya) | 2.34 | 🟢 Normal | -0.050 |  |
| 2026-12-16 14:02:51 | Glencourse (Kelani Ganga) | 10.46 | 🟢 Normal | -0.021 |  |
| 2026-12-16 14:02:41 | Katharagama (Menik Ganga) | 0.27 | 🟢 Normal | -0.010 |  |
| 2026-12-16 14:02:37 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.79 | 🟢 Normal | -0.080 |  |
| 2026-12-16 14:02:36 | Hanwella (Kelani Ganga) | 2.51 | 🟢 Normal | -0.060 |  |
| 2026-12-16 14:02:24 | Kithulgala (Kelani Ganga) | 1.72 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-16 14:02:22 | Deraniyagala (Kelani Ganga) | 0.82 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-16 14:02:02 | Padiyathalawa (Maduru Oya) | 1.11 | 🟢 Normal | 0.000 |  |
| 2026-12-16 14:02:00 | Manampitiya (Mahaweli Ganga) | 2.91 | 🟢 Normal | -0.020 |  |
| 2026-12-16 14:01:59 | Moraketiya (Walawe Ganga) | 1.80 | 🟢 Normal | -0.022 |  |
| 2026-12-16 14:01:55 | Wellawaya (Kirindi Oya) | 0.89 | 🟢 Normal | -0.010 |  |
| 2026-12-16 14:01:24 | Nawalapitiya (Mahaweli Ganga) | 1.20 | 🟢 Normal | -0.010 |  |
| 2026-12-16 14:01:15 | Weraganthota (Mahaweli Ganga) | -0.98 | 🟢 Normal | 0.059 | 🔺 Rising |
| 2026-12-16 14:00:08 | Siyambalanduwa (Heda Oya) | 1.00 | 🟢 Normal | -0.010 |  |
| 2026-12-16 14:00:07 | Nakkala (Kumbukkan Oya) | 1.35 | 🟢 Normal | -0.010 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-16 14:06:02 | Nagalagam Street (Kelani Ganga) | 0.40 | 🟢 Normal | 0.094 | 🔺 Rising |
| 2026-12-16 14:01:15 | Weraganthota (Mahaweli Ganga) | -0.98 | 🟢 Normal | 0.059 | 🔺 Rising |
| 2026-12-16 14:02:24 | Kithulgala (Kelani Ganga) | 1.72 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-16 14:02:22 | Deraniyagala (Kelani Ganga) | 0.82 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-16 14:06:58 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-16 14:03:15 | Galgamuwa (Mee Oya) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-16 14:03:28 | Norwood (Kelani Ganga) | 0.83 | 🟢 Normal | 0.000 |  |
| 2026-12-16 14:02:02 | Padiyathalawa (Maduru Oya) | 1.11 | 🟢 Normal | 0.000 |  |
| 2026-12-16 14:03:50 | Holombuwa (Kelani Ganga) | 0.79 | 🟢 Normal | 0.000 |  |
| 2026-12-16 14:12:05 | Pitabeddara (Nilwala Ganga) | 1.08 | 🟢 Normal | -0.009 |  |
| 2026-12-16 14:07:49 | Thanamalwila (Kirindi Oya) | 1.22 | 🟢 Normal | -0.009 |  |
| 2026-12-16 14:08:22 | Thanthirimale (Malwathu Oya) | 2.24 | 🟢 Normal | -0.009 |  |
| 2026-12-16 14:11:23 | Giriulla (Maha Oya) | 1.82 | 🟢 Normal | -0.009 |  |
| 2026-12-16 14:06:40 | Thaldena (Mahaweli Ganga) | 0.81 | 🟢 Normal | -0.009 |  |
| 2026-12-16 14:08:56 | Urawa (Nilwala Ganga) | 1.11 | 🟢 Normal | -0.010 |  |
| 2026-12-16 14:01:24 | Nawalapitiya (Mahaweli Ganga) | 1.20 | 🟢 Normal | -0.010 |  |
| 2026-12-16 14:00:08 | Siyambalanduwa (Heda Oya) | 1.00 | 🟢 Normal | -0.010 |  |
| 2026-12-16 14:00:07 | Nakkala (Kumbukkan Oya) | 1.35 | 🟢 Normal | -0.010 |  |
| 2026-12-16 14:01:55 | Wellawaya (Kirindi Oya) | 0.89 | 🟢 Normal | -0.010 |  |
| 2026-12-16 14:02:41 | Katharagama (Menik Ganga) | 0.27 | 🟢 Normal | -0.010 |  |
| 2026-12-16 14:04:48 | Kuda Oya (Kirindi Oya) | 1.56 | 🟢 Normal | -0.012 |  |
| 2026-12-16 14:13:41 | Dunamale (Aththanagalu Oya) | 2.34 | 🟢 Normal | -0.017 |  |
| 2026-12-16 14:05:08 | Magura (Kalu Ganga) | 1.67 | 🟢 Normal | -0.019 |  |
| 2026-12-16 14:07:06 | Peradeniya (Mahaweli Ganga) | 3.25 | 🟢 Normal | -0.019 |  |
| 2026-12-16 14:06:00 | Badalgama (Maha Oya) | 3.07 | 🟢 Normal | -0.019 |  |
| 2026-12-16 14:02:00 | Manampitiya (Mahaweli Ganga) | 2.91 | 🟢 Normal | -0.020 |  |
| 2026-12-16 14:02:51 | Glencourse (Kelani Ganga) | 10.46 | 🟢 Normal | -0.021 |  |
| 2026-12-16 14:03:12 | Horowpothana (Yan Oya) | 2.28 | 🟢 Normal | -0.022 |  |
| 2026-12-16 14:01:59 | Moraketiya (Walawe Ganga) | 1.80 | 🟢 Normal | -0.022 |  |
| 2026-12-16 14:04:01 | Thawalama (Gin Ganga) | 1.78 | 🟢 Normal | -0.022 |  |
| 2026-12-16 14:09:13 | Baddegama (Gin Ganga) | 2.14 | 🟢 Normal | -0.032 |  |
| 2026-12-16 14:14:06 | Rathnapura (Kalu Ganga) | 1.92 | 🟢 Normal | -0.034 |  |
| 2026-12-16 14:04:46 | Putupaula (Kalu Ganga) | 1.13 | 🟢 Normal | -0.038 |  |
| 2026-12-16 14:04:14 | Thalgahagoda (Nilwala Ganga) | 1.02 | 🟢 Normal | -0.043 |  |
| 2026-12-16 14:13:49 | Panadugama (Nilwala Ganga) | 4.19 | 🟢 Normal | -0.043 |  |
| 2026-12-16 14:03:11 | Moragaswewa (Deduru Oya) | 2.34 | 🟢 Normal | -0.050 |  |
| 2026-12-16 14:02:36 | Hanwella (Kelani Ganga) | 2.51 | 🟢 Normal | -0.060 |  |
| 2026-12-16 14:02:37 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.79 | 🟢 Normal | -0.080 |  |
| 2026-12-16 14:03:22 | Ellagawa (Kalu Ganga) | 6.19 | 🟢 Normal | -0.110 |  |

## River Water Level Charts by Station

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)