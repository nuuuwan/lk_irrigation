# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2027--01--01_04:02:53-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **358,091 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **16** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2027-01-01 04:02:53 | Giriulla (Maha Oya) | 1.10 | 🟢 Normal | 0.000 |  |
| 2027-01-01 04:02:38 | Yaka Wewa (Ma Oya) | 0.59 | 🟢 Normal | 0.000 |  |
| 2027-01-01 04:02:37 | Kithulgala (Kelani Ganga) | 1.56 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2027-01-01 04:02:30 | Norwood (Kelani Ganga) | 0.71 | 🟢 Normal | 0.000 |  |
| 2027-01-01 04:02:20 | Deraniyagala (Kelani Ganga) | 0.41 | 🟢 Normal | 0.000 |  |
| 2027-01-01 04:02:13 | Moragaswewa (Deduru Oya) | 0.67 | 🟢 Normal | -0.049 |  |
| 2027-01-01 04:02:08 | Thanamalwila (Kirindi Oya) | 1.50 | 🟢 Normal | -0.007 |  |
| 2027-01-01 04:01:40 | Nakkala (Kumbukkan Oya) | 1.63 | 🟢 Normal | -0.010 |  |
| 2027-01-01 04:01:39 | Glencourse (Kelani Ganga) | 9.34 | 🟢 Normal | -0.021 |  |
| 2027-01-01 04:01:33 | Thaldena (Mahaweli Ganga) | 1.25 | 🟢 Normal | 0.129 | 🔺 Rising |
| 2027-01-01 04:01:29 | Holombuwa (Kelani Ganga) | 0.43 | 🟢 Normal | -0.011 |  |
| 2027-01-01 04:01:27 | Moraketiya (Walawe Ganga) | 1.76 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2027-01-01 04:01:24 | Nawalapitiya (Mahaweli Ganga) | 0.94 | 🟢 Normal | 0.000 |  |
| 2027-01-01 04:01:13 | Ellagawa (Kalu Ganga) | 4.77 | 🟢 Normal | -0.020 |  |
| 2027-01-01 04:00:38 | Padiyathalawa (Maduru Oya) | 1.34 | 🟢 Normal | 0.000 |  |
| 2027-01-01 04:00:28 | Peradeniya (Mahaweli Ganga) | 1.94 | 🟢 Normal | -0.022 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2027-01-01 04:01:33 | Thaldena (Mahaweli Ganga) | 1.25 | 🟢 Normal | 0.129 | 🔺 Rising |
| 2027-01-01 03:09:06 | Nagalagam Street (Kelani Ganga) | 0.37 | 🟢 Normal | 0.082 | 🔺 Rising |
| 2027-01-01 03:02:37 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.48 | 🟢 Normal | 0.070 | 🔺 Rising |
| 2027-01-01 03:05:52 | Hanwella (Kelani Ganga) | 0.79 | 🟢 Normal | 0.051 | 🔺 Rising |
| 2027-01-01 00:00:25 | Magura (Kalu Ganga) | 1.50 | 🟢 Normal | 0.022 | 🔺 Rising |
| 2027-01-01 04:02:37 | Kithulgala (Kelani Ganga) | 1.56 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2027-01-01 04:01:27 | Moraketiya (Walawe Ganga) | 1.76 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2027-01-01 03:01:06 | Wellawaya (Kirindi Oya) | 1.39 | 🟢 Normal | 0.000 |  |
| 2027-01-01 04:01:24 | Nawalapitiya (Mahaweli Ganga) | 0.94 | 🟢 Normal | 0.000 |  |
| 2027-01-01 04:02:38 | Yaka Wewa (Ma Oya) | 0.59 | 🟢 Normal | 0.000 |  |
| 2027-01-01 04:02:53 | Giriulla (Maha Oya) | 1.10 | 🟢 Normal | 0.000 |  |
| 2027-01-01 03:03:52 | Horowpothana (Yan Oya) | 2.39 | 🟢 Normal | 0.000 |  |
| 2026-12-31 18:02:18 | Galgamuwa (Mee Oya) | 0.36 | 🟢 Normal | 0.000 |  |
| 2027-01-01 04:02:30 | Norwood (Kelani Ganga) | 0.71 | 🟢 Normal | 0.000 |  |
| 2027-01-01 04:02:20 | Deraniyagala (Kelani Ganga) | 0.41 | 🟢 Normal | 0.000 |  |
| 2027-01-01 03:05:58 | Baddegama (Gin Ganga) | 1.71 | 🟢 Normal | 0.000 |  |
| 2027-01-01 03:04:32 | Panadugama (Nilwala Ganga) | 3.00 | 🟢 Normal | 0.000 |  |
| 2027-01-01 04:00:38 | Padiyathalawa (Maduru Oya) | 1.34 | 🟢 Normal | 0.000 |  |
| 2027-01-01 03:04:51 | Siyambalanduwa (Heda Oya) | 1.37 | 🟢 Normal | 0.000 |  |
| 2027-01-01 03:04:12 | Dunamale (Aththanagalu Oya) | 1.90 | 🟢 Normal | 0.000 |  |
| 2027-01-01 03:17:34 | Katharagama (Menik Ganga) | 0.34 | 🟢 Normal | 0.000 |  |
| 2027-01-01 03:06:01 | Badalgama (Maha Oya) | 2.25 | 🟢 Normal | 0.000 |  |
| 2027-01-01 02:00:44 | Manampitiya (Mahaweli Ganga) | 2.55 | 🟢 Normal | 0.000 |  |
| 2026-12-31 18:02:18 | Thanthirimale (Malwathu Oya) | 1.38 | 🟢 Normal | 0.000 |  |
| 2027-01-01 03:19:44 | Thawalama (Gin Ganga) | 2.42 | 🟢 Normal | 0.000 |  |
| 2027-01-01 02:03:32 | Urawa (Nilwala Ganga) | 0.58 | 🟢 Normal | 0.000 |  |
| 2027-01-01 02:01:45 | Thalgahagoda (Nilwala Ganga) | 0.50 | 🟢 Normal | 0.000 |  |
| 2027-01-01 03:01:29 | Kuda Oya (Kirindi Oya) | 1.54 | 🟢 Normal | 0.000 |  |
| 2027-01-01 04:02:08 | Thanamalwila (Kirindi Oya) | 1.50 | 🟢 Normal | -0.007 |  |
| 2027-01-01 02:06:37 | Rathnapura (Kalu Ganga) | 1.33 | 🟢 Normal | -0.010 |  |
| 2027-01-01 04:01:40 | Nakkala (Kumbukkan Oya) | 1.63 | 🟢 Normal | -0.010 |  |
| 2027-01-01 04:01:29 | Holombuwa (Kelani Ganga) | 0.43 | 🟢 Normal | -0.011 |  |
| 2027-01-01 03:04:01 | Pitabeddara (Nilwala Ganga) | 0.99 | 🟢 Normal | -0.020 |  |
| 2027-01-01 04:01:13 | Ellagawa (Kalu Ganga) | 4.77 | 🟢 Normal | -0.020 |  |
| 2027-01-01 04:01:39 | Glencourse (Kelani Ganga) | 9.34 | 🟢 Normal | -0.021 |  |
| 2027-01-01 04:00:28 | Peradeniya (Mahaweli Ganga) | 1.94 | 🟢 Normal | -0.022 |  |
| 2027-01-01 04:02:13 | Moragaswewa (Deduru Oya) | 0.67 | 🟢 Normal | -0.049 |  |
| 2027-01-01 03:14:16 | Putupaula (Kalu Ganga) | 0.42 | 🟢 Normal | -0.078 |  |
| 2026-12-31 18:00:51 | Weraganthota (Mahaweli Ganga) | -0.61 | 🟢 Normal | -7.875 |  |

## River Water Level Charts by Station

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)