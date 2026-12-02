# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--02_14:14:06-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **331,613 measurements** from **39** stations.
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
| 2026-12-02 14:14:06 | Thawalama (Gin Ganga) | 2.00 | 🟢 Normal | 0.028 | 🔺 Rising |
| 2026-12-02 14:13:14 | Horowpothana (Yan Oya) | 2.24 | 🟢 Normal | 0.062 | 🔺 Rising |
| 2026-12-02 14:11:57 | Baddegama (Gin Ganga) | 1.65 | 🟢 Normal | 0.089 | 🔺 Rising |
| 2026-12-02 14:10:53 | Peradeniya (Mahaweli Ganga) | 2.80 | 🟢 Normal | -0.009 |  |
| 2026-12-02 14:09:39 | Magura (Kalu Ganga) | 1.79 | 🟢 Normal | 0.000 |  |
| 2026-12-02 14:09:37 | Magura (Kalu Ganga) | 1.79 | 🟢 Normal | 0.000 |  |
| 2026-12-02 14:09:05 | Padiyathalawa (Maduru Oya) | 0.44 | 🟢 Normal | -0.009 |  |
| 2026-12-02 14:08:14 | Norwood (Kelani Ganga) | 1.18 | 🟢 Normal | 0.367 | 🔺 Rising |
| 2026-12-02 14:08:03 | Badalgama (Maha Oya) | 2.60 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-02 14:07:07 | Ellagawa (Kalu Ganga) | 5.66 | 🟢 Normal | 0.119 | 🔺 Rising |
| 2026-12-02 14:07:02 | Urawa (Nilwala Ganga) | 0.95 | 🟢 Normal | -0.022 |  |
| 2026-12-02 14:06:22 | Giriulla (Maha Oya) | 1.35 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-02 14:06:21 | Dunamale (Aththanagalu Oya) | 1.90 | 🟢 Normal | 0.000 |  |
| 2026-12-02 14:06:19 | Thanamalwila (Kirindi Oya) | 1.23 | 🟢 Normal | 0.000 |  |
| 2026-12-02 14:06:03 | Glencourse (Kelani Ganga) | 9.78 | 🟢 Normal | 0.095 | 🔺 Rising |
| 2026-12-02 14:05:45 | Kuda Oya (Kirindi Oya) | 1.59 | 🟢 Normal | -0.009 |  |
| 2026-12-02 14:05:23 | Deraniyagala (Kelani Ganga) | 0.52 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-02 14:05:20 | Thalgahagoda (Nilwala Ganga) | 1.08 | 🟢 Normal | -0.020 |  |
| 2026-12-02 14:05:01 | Hanwella (Kelani Ganga) | 1.50 | 🟢 Normal | 0.000 |  |
| 2026-12-02 14:05:00 | Moraketiya (Walawe Ganga) | 1.74 | 🟢 Normal | -0.010 |  |
| 2026-12-02 14:04:35 | Thaldena (Mahaweli Ganga) | 0.74 | 🟢 Normal | 0.302 | 🔺 Rising |
| 2026-12-02 14:04:31 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.87 | 🟢 Normal | 0.069 | 🔺 Rising |
| 2026-12-02 14:04:29 | Panadugama (Nilwala Ganga) | 4.15 | 🟢 Normal | 0.000 |  |
| 2026-12-02 14:03:51 | Nagalagam Street (Kelani Ganga) | 0.37 | 🟢 Normal | 0.016 | 🔺 Rising |
| 2026-12-02 14:03:43 | Moragaswewa (Deduru Oya) | 0.45 | 🟢 Normal | -0.010 |  |
| 2026-12-02 14:03:37 | Kithulgala (Kelani Ganga) | 1.75 | 🟢 Normal | 0.041 | 🔺 Rising |
| 2026-12-02 14:03:24 | Siyambalanduwa (Heda Oya) | 0.70 | 🟢 Normal | -0.009 |  |
| 2026-12-02 14:03:22 | Manampitiya (Mahaweli Ganga) | 1.56 | 🟢 Normal | 0.000 |  |
| 2026-12-02 14:03:07 | Rathnapura (Kalu Ganga) | 1.87 | 🟢 Normal | -0.030 |  |
| 2026-12-02 14:02:34 | Thanthirimale (Malwathu Oya) | 1.55 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-02 14:02:19 | Yaka Wewa (Ma Oya) | 0.65 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-02 14:02:18 | Weraganthota (Mahaweli Ganga) | -1.96 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-02 14:02:16 | Pitabeddara (Nilwala Ganga) | 1.38 | 🟢 Normal | 0.042 | 🔺 Rising |
| 2026-12-02 14:02:07 | Galgamuwa (Mee Oya) | 0.28 | 🟢 Normal | 0.000 |  |
| 2026-12-02 14:01:59 | Putupaula (Kalu Ganga) | 0.67 | 🟢 Normal | -0.032 |  |
| 2026-12-02 14:01:15 | Katharagama (Menik Ganga) | 0.42 | 🟢 Normal | -0.043 |  |
| 2026-12-02 14:01:09 | Nawalapitiya (Mahaweli Ganga) | 1.11 | 🟢 Normal | 0.000 |  |
| 2026-12-02 14:00:45 | Nakkala (Kumbukkan Oya) | 0.98 | 🟢 Normal | 0.041 | 🔺 Rising |
| 2026-12-02 14:00:12 | Wellawaya (Kirindi Oya) | 1.27 | 🟢 Normal | 0.010 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-02 14:08:14 | Norwood (Kelani Ganga) | 1.18 | 🟢 Normal | 0.367 | 🔺 Rising |
| 2026-12-02 14:04:35 | Thaldena (Mahaweli Ganga) | 0.74 | 🟢 Normal | 0.302 | 🔺 Rising |
| 2026-12-02 14:07:07 | Ellagawa (Kalu Ganga) | 5.66 | 🟢 Normal | 0.119 | 🔺 Rising |
| 2026-12-02 14:06:03 | Glencourse (Kelani Ganga) | 9.78 | 🟢 Normal | 0.095 | 🔺 Rising |
| 2026-12-02 14:11:57 | Baddegama (Gin Ganga) | 1.65 | 🟢 Normal | 0.089 | 🔺 Rising |
| 2026-12-02 14:04:31 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.87 | 🟢 Normal | 0.069 | 🔺 Rising |
| 2026-12-02 14:13:14 | Horowpothana (Yan Oya) | 2.24 | 🟢 Normal | 0.062 | 🔺 Rising |
| 2026-12-02 14:02:16 | Pitabeddara (Nilwala Ganga) | 1.38 | 🟢 Normal | 0.042 | 🔺 Rising |
| 2026-12-02 14:03:37 | Kithulgala (Kelani Ganga) | 1.75 | 🟢 Normal | 0.041 | 🔺 Rising |
| 2026-12-02 14:00:45 | Nakkala (Kumbukkan Oya) | 0.98 | 🟢 Normal | 0.041 | 🔺 Rising |
| 2026-12-02 14:02:34 | Thanthirimale (Malwathu Oya) | 1.55 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-02 14:14:06 | Thawalama (Gin Ganga) | 2.00 | 🟢 Normal | 0.028 | 🔺 Rising |
| 2026-12-02 14:02:19 | Yaka Wewa (Ma Oya) | 0.65 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-02 14:08:03 | Badalgama (Maha Oya) | 2.60 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-02 14:03:51 | Nagalagam Street (Kelani Ganga) | 0.37 | 🟢 Normal | 0.016 | 🔺 Rising |
| 2026-12-02 14:00:12 | Wellawaya (Kirindi Oya) | 1.27 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-02 14:02:18 | Weraganthota (Mahaweli Ganga) | -1.96 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-02 14:05:23 | Deraniyagala (Kelani Ganga) | 0.52 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-02 14:06:22 | Giriulla (Maha Oya) | 1.35 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-02 14:01:09 | Nawalapitiya (Mahaweli Ganga) | 1.11 | 🟢 Normal | 0.000 |  |
| 2026-12-02 14:02:07 | Galgamuwa (Mee Oya) | 0.28 | 🟢 Normal | 0.000 |  |
| 2026-12-02 14:09:39 | Magura (Kalu Ganga) | 1.79 | 🟢 Normal | 0.000 |  |
| 2026-12-02 14:05:01 | Hanwella (Kelani Ganga) | 1.50 | 🟢 Normal | 0.000 |  |
| 2026-12-02 14:04:29 | Panadugama (Nilwala Ganga) | 4.15 | 🟢 Normal | 0.000 |  |
| 2026-12-02 14:06:21 | Dunamale (Aththanagalu Oya) | 1.90 | 🟢 Normal | 0.000 |  |
| 2026-12-02 14:03:22 | Manampitiya (Mahaweli Ganga) | 1.56 | 🟢 Normal | 0.000 |  |
| 2026-12-02 14:06:19 | Thanamalwila (Kirindi Oya) | 1.23 | 🟢 Normal | 0.000 |  |
| 2026-12-02 14:10:53 | Peradeniya (Mahaweli Ganga) | 2.80 | 🟢 Normal | -0.009 |  |
| 2026-12-02 14:09:05 | Padiyathalawa (Maduru Oya) | 0.44 | 🟢 Normal | -0.009 |  |
| 2026-12-02 14:05:45 | Kuda Oya (Kirindi Oya) | 1.59 | 🟢 Normal | -0.009 |  |
| 2026-12-02 14:03:24 | Siyambalanduwa (Heda Oya) | 0.70 | 🟢 Normal | -0.009 |  |
| 2026-12-02 14:05:00 | Moraketiya (Walawe Ganga) | 1.74 | 🟢 Normal | -0.010 |  |
| 2026-12-02 14:03:43 | Moragaswewa (Deduru Oya) | 0.45 | 🟢 Normal | -0.010 |  |
| 2026-12-02 14:05:20 | Thalgahagoda (Nilwala Ganga) | 1.08 | 🟢 Normal | -0.020 |  |
| 2026-12-02 14:07:02 | Urawa (Nilwala Ganga) | 0.95 | 🟢 Normal | -0.022 |  |
| 2026-12-02 14:03:07 | Rathnapura (Kalu Ganga) | 1.87 | 🟢 Normal | -0.030 |  |
| 2026-12-02 14:01:59 | Putupaula (Kalu Ganga) | 0.67 | 🟢 Normal | -0.032 |  |
| 2026-12-02 13:02:37 | Holombuwa (Kelani Ganga) | 0.69 | 🟢 Normal | -0.042 |  |
| 2026-12-02 14:01:15 | Katharagama (Menik Ganga) | 0.42 | 🟢 Normal | -0.043 |  |

## River Water Level Charts by Station

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)