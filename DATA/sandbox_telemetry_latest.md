# sandbox_telemetry_parse — 2026-12-16 17:13:42 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3845067 lines=8383
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3749 |
| `process_role_sample` | 3749 |
| `store_fuse_start` | 875 |
| `egress_tunnel` | 5 |
| `boot_stage` | 4 |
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
| `attempt` | {'int': 5} |
| `exitStatus` | {'int': 2} |
| `kind` | {'str': 5} |
| `outcome` | {'str': 5} |
| `runtimeS` | {'int': 2} |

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
| `chromeBrowserPssKb` | {'int': 3749} |
| `chromeGpuPssKb` | {'int': 3749} |
| `chromeOtherPssKb` | {'int': 3749} |
| `chromeProcesses` | {'int': 3749} |
| `chromeProfiles` | {'int': 3749} |
| `chromeRendererMaxPssKb` | {'int': 3749} |
| `chromeRendererPssKb` | {'int': 3749} |
| `chromeRenderers` | {'int': 3749} |
| `chromeTabs` | {'int': 3749} |
| `chromeTabsProbedProfiles` | {'int': 3749} |
| `chromeUtilityPssKb` | {'int': 3749} |
| `desktopPssKb` | {'int': 3749} |
| `hostPssKb` | {'int': 3749} |
| `kind` | {'str': 3749} |
| `memAvailableKb` | {'int': 3749} |
| `memTotalKb` | {'int': 3749} |
| `otherPssKb` | {'int': 3749} |
| `processes` | {'int': 3749} |
| `pssFallbackProcesses` | {'int': 3749} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3749} |
| `boundedLogPssKb` | {'int': 3749} |
| `boxNodeOtherPssKb` | {'int': 3749} |
| `cookiePersistPssKb` | {'int': 3749} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3749} |
| `execDaemonWindowProcesses` | {'int': 3749} |
| `execDaemonWindowPssKb` | {'int': 3749} |
| `kind` | {'str': 3749} |
| `playwrightServerPssKb` | {'int': 3749} |
| `playwrightWorkerPssKb` | {'int': 3749} |
| `sandHostPssKb` | {'int': 3749} |
| `sessionSyncPssKb` | {'int': 3749} |
| `supervisorPssKb` | {'int': 3749} |
| `uaGovernorPssKb` | {'int': 3749} |
| `unrecognizedNodeProcesses` | {'int': 3749} |
| `unrecognizedNodePssKb` | {'int': 3749} |
| `webBotAuthPssKb` | {'int': 3749} |
| `windowRouterPssKb` | {'int': 3749} |
| `xfcePanelPssKb` | {'int': 3749} |
| `xvfbPssKb` | {'int': 3749} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 875} |
| `kind` | {'str': 875} |
| `source` | {'str': 875} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3749 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
