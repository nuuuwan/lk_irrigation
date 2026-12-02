# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--02_10:25:45-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **331,457 measurements** from **39** stations.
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
| 2026-12-02 10:25:45 | Urawa (Nilwala Ganga) | 1.07 | 🟢 Normal | -0.023 |  |
| 2026-12-02 10:24:08 | Thalgahagoda (Nilwala Ganga) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-02 10:17:30 | Panadugama (Nilwala Ganga) | 4.16 | 🟢 Normal | -0.008 |  |
| 2026-12-02 10:15:19 | Magura (Kalu Ganga) | 1.84 | 🟢 Normal | -0.009 |  |
| 2026-12-02 10:13:12 | Weraganthota (Mahaweli Ganga) | -1.98 | 🟢 Normal | 0.000 |  |
| 2026-12-02 10:11:11 | Thaldena (Mahaweli Ganga) | 0.42 | 🟢 Normal | 0.000 |  |
| 2026-12-02 10:08:08 | Holombuwa (Kelani Ganga) | 0.77 | 🟢 Normal | 0.104 | 🔺 Rising |
| 2026-12-02 10:07:22 | Padiyathalawa (Maduru Oya) | 0.40 | 🟢 Normal | 0.000 |  |
| 2026-12-02 10:06:27 | Badalgama (Maha Oya) | 2.58 | 🟢 Normal | 0.000 |  |
| 2026-12-02 10:05:45 | Dunamale (Aththanagalu Oya) | 1.90 | 🟢 Normal | 0.000 |  |
| 2026-12-02 10:05:44 | Baddegama (Gin Ganga) | 1.61 | 🟢 Normal | -0.010 |  |
| 2026-12-02 10:05:16 | Peradeniya (Mahaweli Ganga) | 2.70 | 🟢 Normal | 0.000 |  |
| 2026-12-02 10:05:10 | Thanamalwila (Kirindi Oya) | 1.24 | 🟢 Normal | -0.010 |  |
| 2026-12-02 10:04:51 | Nagalagam Street (Kelani Ganga) | 0.52 | 🟢 Normal | -0.062 |  |
| 2026-12-02 10:04:44 | Rathnapura (Kalu Ganga) | 2.10 | 🟢 Normal | -0.089 |  |
| 2026-12-02 10:04:09 | Deraniyagala (Kelani Ganga) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-02 10:04:07 | Moraketiya (Walawe Ganga) | 1.78 | 🟢 Normal | -0.020 |  |
| 2026-12-02 10:04:03 | Pitabeddara (Nilwala Ganga) | 1.38 | 🟢 Normal | -0.010 |  |
| 2026-12-02 10:04:00 | Giriulla (Maha Oya) | 1.33 | 🟢 Normal | 0.000 |  |
| 2026-12-02 10:03:51 | Manampitiya (Mahaweli Ganga) | 1.50 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-02 10:03:20 | Norwood (Kelani Ganga) | 0.79 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-02 10:03:16 | Kuda Oya (Kirindi Oya) | 1.60 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-02 10:03:14 | Putupaula (Kalu Ganga) | 0.80 | 🟢 Normal | 0.050 | 🔺 Rising |
| 2026-12-02 10:03:03 | Hanwella (Kelani Ganga) | 1.56 | 🟢 Normal | -0.020 |  |
| 2026-12-02 10:03:00 | Moragaswewa (Deduru Oya) | 0.49 | 🟢 Normal | -0.010 |  |
| 2026-12-02 10:02:26 | Thawalama (Gin Ganga) | 1.97 | 🟢 Normal | -0.032 |  |
| 2026-12-02 10:02:20 | Yaka Wewa (Ma Oya) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-02 10:02:13 | Kithulgala (Kelani Ganga) | 1.67 | 🟢 Normal | 0.098 | 🔺 Rising |
| 2026-12-02 10:02:10 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.54 | 🟢 Normal | 0.082 | 🔺 Rising |
| 2026-12-02 10:01:44 | Galgamuwa (Mee Oya) | 0.26 | 🟢 Normal | 0.000 |  |
| 2026-12-02 10:01:33 | Glencourse (Kelani Ganga) | 9.68 | 🟢 Normal | -0.011 |  |
| 2026-12-02 10:01:31 | Siyambalanduwa (Heda Oya) | 0.72 | 🟢 Normal | -0.010 |  |
| 2026-12-02 10:01:30 | Ellagawa (Kalu Ganga) | 5.48 | 🟢 Normal | 0.046 | 🔺 Rising |
| 2026-12-02 10:01:21 | Nawalapitiya (Mahaweli Ganga) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-02 10:01:09 | Katharagama (Menik Ganga) | 0.52 | 🟢 Normal | 0.000 |  |
| 2026-12-02 10:00:58 | Nakkala (Kumbukkan Oya) | 0.88 | 🟢 Normal | 0.000 |  |
| 2026-12-02 10:00:56 | Thanthirimale (Malwathu Oya) | 1.40 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-02 10:00:30 | Horowpothana (Yan Oya) | 2.05 | 🟢 Normal | 0.022 | 🔺 Rising |
| 2026-12-02 10:00:21 | Wellawaya (Kirindi Oya) | 1.26 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-02 10:08:08 | Holombuwa (Kelani Ganga) | 0.77 | 🟢 Normal | 0.104 | 🔺 Rising |
| 2026-12-02 10:02:13 | Kithulgala (Kelani Ganga) | 1.67 | 🟢 Normal | 0.098 | 🔺 Rising |
| 2026-12-02 10:02:10 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.54 | 🟢 Normal | 0.082 | 🔺 Rising |
| 2026-12-02 10:03:14 | Putupaula (Kalu Ganga) | 0.80 | 🟢 Normal | 0.050 | 🔺 Rising |
| 2026-12-02 10:01:30 | Ellagawa (Kalu Ganga) | 5.48 | 🟢 Normal | 0.046 | 🔺 Rising |
| 2026-12-02 10:00:30 | Horowpothana (Yan Oya) | 2.05 | 🟢 Normal | 0.022 | 🔺 Rising |
| 2026-12-02 10:03:20 | Norwood (Kelani Ganga) | 0.79 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-02 10:00:56 | Thanthirimale (Malwathu Oya) | 1.40 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-02 10:03:16 | Kuda Oya (Kirindi Oya) | 1.60 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-02 10:03:51 | Manampitiya (Mahaweli Ganga) | 1.50 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-02 10:13:12 | Weraganthota (Mahaweli Ganga) | -1.98 | 🟢 Normal | 0.000 |  |
| 2026-12-02 10:00:21 | Wellawaya (Kirindi Oya) | 1.26 | 🟢 Normal | 0.000 |  |
| 2026-12-02 10:00:58 | Nakkala (Kumbukkan Oya) | 0.88 | 🟢 Normal | 0.000 |  |
| 2026-12-02 10:01:21 | Nawalapitiya (Mahaweli Ganga) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-02 10:02:20 | Yaka Wewa (Ma Oya) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-02 10:04:00 | Giriulla (Maha Oya) | 1.33 | 🟢 Normal | 0.000 |  |
| 2026-12-02 10:01:44 | Galgamuwa (Mee Oya) | 0.26 | 🟢 Normal | 0.000 |  |
| 2026-12-02 10:04:09 | Deraniyagala (Kelani Ganga) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-02 10:07:22 | Padiyathalawa (Maduru Oya) | 0.40 | 🟢 Normal | 0.000 |  |
| 2026-12-02 10:05:45 | Dunamale (Aththanagalu Oya) | 1.90 | 🟢 Normal | 0.000 |  |
| 2026-12-02 10:11:11 | Thaldena (Mahaweli Ganga) | 0.42 | 🟢 Normal | 0.000 |  |
| 2026-12-02 10:01:09 | Katharagama (Menik Ganga) | 0.52 | 🟢 Normal | 0.000 |  |
| 2026-12-02 10:06:27 | Badalgama (Maha Oya) | 2.58 | 🟢 Normal | 0.000 |  |
| 2026-12-02 10:05:16 | Peradeniya (Mahaweli Ganga) | 2.70 | 🟢 Normal | 0.000 |  |
| 2026-12-02 10:24:08 | Thalgahagoda (Nilwala Ganga) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-02 10:17:30 | Panadugama (Nilwala Ganga) | 4.16 | 🟢 Normal | -0.008 |  |
| 2026-12-02 10:15:19 | Magura (Kalu Ganga) | 1.84 | 🟢 Normal | -0.009 |  |
| 2026-12-02 10:03:00 | Moragaswewa (Deduru Oya) | 0.49 | 🟢 Normal | -0.010 |  |
| 2026-12-02 10:04:03 | Pitabeddara (Nilwala Ganga) | 1.38 | 🟢 Normal | -0.010 |  |
| 2026-12-02 10:05:10 | Thanamalwila (Kirindi Oya) | 1.24 | 🟢 Normal | -0.010 |  |
| 2026-12-02 10:01:31 | Siyambalanduwa (Heda Oya) | 0.72 | 🟢 Normal | -0.010 |  |
| 2026-12-02 10:05:44 | Baddegama (Gin Ganga) | 1.61 | 🟢 Normal | -0.010 |  |
| 2026-12-02 10:01:33 | Glencourse (Kelani Ganga) | 9.68 | 🟢 Normal | -0.011 |  |
| 2026-12-02 10:03:03 | Hanwella (Kelani Ganga) | 1.56 | 🟢 Normal | -0.020 |  |
| 2026-12-02 10:04:07 | Moraketiya (Walawe Ganga) | 1.78 | 🟢 Normal | -0.020 |  |
| 2026-12-02 10:25:45 | Urawa (Nilwala Ganga) | 1.07 | 🟢 Normal | -0.023 |  |
| 2026-12-02 10:02:26 | Thawalama (Gin Ganga) | 1.97 | 🟢 Normal | -0.032 |  |
| 2026-12-02 10:04:51 | Nagalagam Street (Kelani Ganga) | 0.52 | 🟢 Normal | -0.062 |  |
| 2026-12-02 10:04:44 | Rathnapura (Kalu Ganga) | 2.10 | 🟢 Normal | -0.089 |  |

## River Water Level Charts by Station

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)