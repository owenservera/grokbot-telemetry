# sandbox_telemetry_parse — 2026-12-14 20:32:30 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1902245 lines=4195
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1857 |
| `process_role_sample` | 1857 |
| `store_fuse_start` | 473 |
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
| `chromeBrowserPssKb` | {'int': 1857} |
| `chromeGpuPssKb` | {'int': 1857} |
| `chromeOtherPssKb` | {'int': 1857} |
| `chromeProcesses` | {'int': 1857} |
| `chromeProfiles` | {'int': 1857} |
| `chromeRendererMaxPssKb` | {'int': 1857} |
| `chromeRendererPssKb` | {'int': 1857} |
| `chromeRenderers` | {'int': 1857} |
| `chromeTabs` | {'int': 1857} |
| `chromeTabsProbedProfiles` | {'int': 1857} |
| `chromeUtilityPssKb` | {'int': 1857} |
| `desktopPssKb` | {'int': 1857} |
| `hostPssKb` | {'int': 1857} |
| `kind` | {'str': 1857} |
| `memAvailableKb` | {'int': 1857} |
| `memTotalKb` | {'int': 1857} |
| `otherPssKb` | {'int': 1857} |
| `processes` | {'int': 1857} |
| `pssFallbackProcesses` | {'int': 1857} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1857} |
| `boundedLogPssKb` | {'int': 1857} |
| `boxNodeOtherPssKb` | {'int': 1857} |
| `cookiePersistPssKb` | {'int': 1857} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 1857} |
| `execDaemonWindowProcesses` | {'int': 1857} |
| `execDaemonWindowPssKb` | {'int': 1857} |
| `kind` | {'str': 1857} |
| `playwrightServerPssKb` | {'int': 1857} |
| `playwrightWorkerPssKb` | {'int': 1857} |
| `sandHostPssKb` | {'int': 1857} |
| `sessionSyncPssKb` | {'int': 1857} |
| `supervisorPssKb` | {'int': 1857} |
| `uaGovernorPssKb` | {'int': 1857} |
| `unrecognizedNodeProcesses` | {'int': 1857} |
| `unrecognizedNodePssKb` | {'int': 1857} |
| `webBotAuthPssKb` | {'int': 1857} |
| `windowRouterPssKb` | {'int': 1857} |
| `xfcePanelPssKb` | {'int': 1857} |
| `xvfbPssKb` | {'int': 1857} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 473} |
| `kind` | {'str': 473} |
| `source` | {'str': 473} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1857 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
