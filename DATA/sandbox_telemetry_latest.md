# sandbox_telemetry_parse — 2026-12-14 21:09:23 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1926938 lines=4249
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1881 |
| `process_role_sample` | 1881 |
| `store_fuse_start` | 479 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
| `host_boot_fetch` | 1 |

## schema (key → value types) by kind

### `boot_stage`

| key | types |
|-----|-------|
| `durationMs` | {'int': 4} |
| `kind` | {'str': 4} |
| `stage` | {'str': 4} |

### `egress_tunnel`

| key | types |
|-----|-------|
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

### `host_boot_fetch`

| key | types |
|-----|-------|
| `durationMs` | {'int': 1} |
| `fromVersion` | {'str': 1} |
| `kind` | {'str': 1} |
| `outcome` | {'str': 1} |
| `reason` | {'str': 1} |
| `swapMs` | {'int': 1} |
| `toVersion` | {'str': 1} |

### `memory_sample`

| key | types |
|-----|-------|
| `chromeBrowserPssKb` | {'int': 1881} |
| `chromeGpuPssKb` | {'int': 1881} |
| `chromeOtherPssKb` | {'int': 1881} |
| `chromeProcesses` | {'int': 1881} |
| `chromeProfiles` | {'int': 1881} |
| `chromeRendererMaxPssKb` | {'int': 1881} |
| `chromeRendererPssKb` | {'int': 1881} |
| `chromeRenderers` | {'int': 1881} |
| `chromeTabs` | {'int': 1881} |
| `chromeTabsProbedProfiles` | {'int': 1881} |
| `chromeUtilityPssKb` | {'int': 1881} |
| `desktopPssKb` | {'int': 1881} |
| `hostPssKb` | {'int': 1881} |
| `kind` | {'str': 1881} |
| `memAvailableKb` | {'int': 1881} |
| `memTotalKb` | {'int': 1881} |
| `otherPssKb` | {'int': 1881} |
| `processes` | {'int': 1881} |
| `pssFallbackProcesses` | {'int': 1881} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1881} |
| `boundedLogPssKb` | {'int': 1881} |
| `boxNodeOtherPssKb` | {'int': 1881} |
| `cookiePersistPssKb` | {'int': 1881} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 1881} |
| `execDaemonWindowProcesses` | {'int': 1881} |
| `execDaemonWindowPssKb` | {'int': 1881} |
| `kind` | {'str': 1881} |
| `playwrightServerPssKb` | {'int': 1881} |
| `playwrightWorkerPssKb` | {'int': 1881} |
| `sandHostPssKb` | {'int': 1881} |
| `sessionSyncPssKb` | {'int': 1881} |
| `supervisorPssKb` | {'int': 1881} |
| `uaGovernorPssKb` | {'int': 1881} |
| `unrecognizedNodeProcesses` | {'int': 1881} |
| `unrecognizedNodePssKb` | {'int': 1881} |
| `webBotAuthPssKb` | {'int': 1881} |
| `windowRouterPssKb` | {'int': 1881} |
| `xfcePanelPssKb` | {'int': 1881} |
| `xvfbPssKb` | {'int': 1881} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 479} |
| `kind` | {'str': 479} |
| `source` | {'str': 479} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1881 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
