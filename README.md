# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--02_02:29:31-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **331,152 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **30** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-02 02:29:31 | Thalgahagoda (Nilwala Ganga) | 1.17 | 🟢 Normal | -0.012 |  |
| 2026-12-02 02:28:36 | Panadugama (Nilwala Ganga) | 4.28 | 🟢 Normal | -0.015 |  |
| 2026-12-02 02:20:37 | Badalgama (Maha Oya) | 2.63 | 🟢 Normal | -0.017 |  |
| 2026-12-02 02:13:48 | Nagalagam Street (Kelani Ganga) | 0.46 | 🟢 Normal | -0.031 |  |
| 2026-12-02 02:13:29 | Baddegama (Gin Ganga) | 1.53 | 🟢 Normal | 0.070 | 🔺 Rising |
| 2026-12-02 02:13:13 | Magura (Kalu Ganga) | 2.07 | 🟢 Normal | -0.019 |  |
| 2026-12-02 02:11:20 | Rathnapura (Kalu Ganga) | 2.59 | 🟢 Normal | 0.266 | 🔺 Rising |
| 2026-12-02 02:10:14 | Holombuwa (Kelani Ganga) | 0.67 | 🟢 Normal | 0.000 |  |
| 2026-12-02 02:07:48 | Nawalapitiya (Mahaweli Ganga) | 1.16 | 🟢 Normal | -0.009 |  |
| 2026-12-02 02:06:48 | Urawa (Nilwala Ganga) | 1.49 | 🟢 Normal | -0.029 |  |
| 2026-12-02 02:05:23 | Thaldena (Mahaweli Ganga) | 0.41 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-02 02:04:50 | Hanwella (Kelani Ganga) | 1.54 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-02 02:03:53 | Thawalama (Gin Ganga) | 2.17 | 🟢 Normal | -0.020 |  |
| 2026-12-02 02:03:52 | Manampitiya (Mahaweli Ganga) | 1.19 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-02 02:03:22 | Kithulgala (Kelani Ganga) | 1.68 | 🟢 Normal | 0.000 |  |
| 2026-12-02 02:02:53 | Norwood (Kelani Ganga) | 0.79 | 🟢 Normal | 0.000 |  |
| 2026-12-02 02:02:40 | Moraketiya (Walawe Ganga) | 1.10 | 🟢 Normal | -0.021 |  |
| 2026-12-02 02:02:25 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.18 | 🟢 Normal | -0.020 |  |
| 2026-12-02 02:02:25 | Siyambalanduwa (Heda Oya) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-02 02:02:22 | Katharagama (Menik Ganga) | 0.53 | 🟢 Normal | 0.000 |  |
| 2026-12-02 02:02:19 | Wellawaya (Kirindi Oya) | 1.13 | 🟢 Normal | -0.010 |  |
| 2026-12-02 02:02:15 | Glencourse (Kelani Ganga) | 9.91 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-02 02:02:04 | Yaka Wewa (Ma Oya) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-12-02 02:01:55 | Dunamale (Aththanagalu Oya) | 1.90 | 🟢 Normal | 0.000 |  |
| 2026-12-02 02:01:53 | Moragaswewa (Deduru Oya) | 0.53 | 🟢 Normal | 0.000 |  |
| 2026-12-02 02:01:43 | Giriulla (Maha Oya) | 1.35 | 🟢 Normal | 0.000 |  |
| 2026-12-02 02:01:32 | Horowpothana (Yan Oya) | 1.94 | 🟢 Normal | 0.023 | 🔺 Rising |
| 2026-12-02 02:01:20 | Ellagawa (Kalu Ganga) | 5.06 | 🟢 Normal | -0.010 |  |
| 2026-12-02 02:01:00 | Nakkala (Kumbukkan Oya) | 0.90 | 🟢 Normal | -0.020 |  |
| 2026-12-02 02:00:18 | Peradeniya (Mahaweli Ganga) | 2.38 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-02 02:11:20 | Rathnapura (Kalu Ganga) | 2.59 | 🟢 Normal | 0.266 | 🔺 Rising |
| 2026-12-02 02:13:29 | Baddegama (Gin Ganga) | 1.53 | 🟢 Normal | 0.070 | 🔺 Rising |
| 2026-12-02 02:04:50 | Hanwella (Kelani Ganga) | 1.54 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-02 02:01:32 | Horowpothana (Yan Oya) | 1.94 | 🟢 Normal | 0.023 | 🔺 Rising |
| 2026-12-02 01:01:24 | Pitabeddara (Nilwala Ganga) | 1.28 | 🟢 Normal | 0.012 | 🔺 Rising |
| 2026-12-02 02:05:23 | Thaldena (Mahaweli Ganga) | 0.41 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-02 02:03:52 | Manampitiya (Mahaweli Ganga) | 1.19 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-02 02:02:15 | Glencourse (Kelani Ganga) | 9.91 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-02 01:04:37 | Deraniyagala (Kelani Ganga) | 0.60 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-02 01:06:25 | Kuda Oya (Kirindi Oya) | 1.55 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-02 02:03:22 | Kithulgala (Kelani Ganga) | 1.68 | 🟢 Normal | 0.000 |  |
| 2026-12-01 18:03:05 | Weraganthota (Mahaweli Ganga) | -2.02 | 🟢 Normal | 0.000 |  |
| 2026-12-02 02:01:53 | Moragaswewa (Deduru Oya) | 0.53 | 🟢 Normal | 0.000 |  |
| 2026-12-02 02:02:04 | Yaka Wewa (Ma Oya) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-12-02 02:01:43 | Giriulla (Maha Oya) | 1.35 | 🟢 Normal | 0.000 |  |
| 2026-12-01 18:02:18 | Galgamuwa (Mee Oya) | 0.14 | 🟢 Normal | 0.000 |  |
| 2026-12-02 02:02:53 | Norwood (Kelani Ganga) | 0.79 | 🟢 Normal | 0.000 |  |
| 2026-12-02 00:59:25 | Padiyathalawa (Maduru Oya) | 0.39 | 🟢 Normal | 0.000 |  |
| 2026-12-02 02:02:25 | Siyambalanduwa (Heda Oya) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-02 02:01:55 | Dunamale (Aththanagalu Oya) | 1.90 | 🟢 Normal | 0.000 |  |
| 2026-12-02 02:02:22 | Katharagama (Menik Ganga) | 0.53 | 🟢 Normal | 0.000 |  |
| 2026-12-02 02:10:14 | Holombuwa (Kelani Ganga) | 0.67 | 🟢 Normal | 0.000 |  |
| 2026-12-01 18:00:47 | Thanthirimale (Malwathu Oya) | 1.07 | 🟢 Normal | 0.000 |  |
| 2026-12-02 02:00:18 | Peradeniya (Mahaweli Ganga) | 2.38 | 🟢 Normal | 0.000 |  |
| 2026-12-02 00:02:09 | Thanamalwila (Kirindi Oya) | 1.27 | 🟢 Normal | 0.000 |  |
| 2026-12-02 02:07:48 | Nawalapitiya (Mahaweli Ganga) | 1.16 | 🟢 Normal | -0.009 |  |
| 2026-12-02 02:01:20 | Ellagawa (Kalu Ganga) | 5.06 | 🟢 Normal | -0.010 |  |
| 2026-12-02 02:02:19 | Wellawaya (Kirindi Oya) | 1.13 | 🟢 Normal | -0.010 |  |
| 2026-12-02 02:29:31 | Thalgahagoda (Nilwala Ganga) | 1.17 | 🟢 Normal | -0.012 |  |
| 2026-12-02 02:28:36 | Panadugama (Nilwala Ganga) | 4.28 | 🟢 Normal | -0.015 |  |
| 2026-12-02 02:20:37 | Badalgama (Maha Oya) | 2.63 | 🟢 Normal | -0.017 |  |
| 2026-12-02 02:13:13 | Magura (Kalu Ganga) | 2.07 | 🟢 Normal | -0.019 |  |
| 2026-12-02 02:03:53 | Thawalama (Gin Ganga) | 2.17 | 🟢 Normal | -0.020 |  |
| 2026-12-02 02:01:00 | Nakkala (Kumbukkan Oya) | 0.90 | 🟢 Normal | -0.020 |  |
| 2026-12-02 02:02:25 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.18 | 🟢 Normal | -0.020 |  |
| 2026-12-02 02:02:40 | Moraketiya (Walawe Ganga) | 1.10 | 🟢 Normal | -0.021 |  |
| 2026-12-02 02:06:48 | Urawa (Nilwala Ganga) | 1.49 | 🟢 Normal | -0.029 |  |
| 2026-12-02 02:13:48 | Nagalagam Street (Kelani Ganga) | 0.46 | 🟢 Normal | -0.031 |  |
| 2026-12-02 00:05:05 | Putupaula (Kalu Ganga) | 0.78 | 🟢 Normal | -0.054 |  |

## River Water Level Charts by Station

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)